# VC6 matching quirks

Things we have run into while matching functions against `10.5.exe` with MSVC 6. Each entry
lists what you see in the diff, what caused it, and the function where it was found, so you
can look at a real example.

Add to this file when you find something new. Keep entries short and point at a function.

## Before you start: things that hide or fake a match

**A marker at an address that isn't in `og_function_data_v105.csv` is never verified.** Three
`MATCH_FUNC`s at unlisted addresses (0x419CD0, 0x4AD0D0, 0x4ADDE0) turned out not to match. Add
the address to the csv (size from the target asm dump: `dump_target_asm.py` dumps the bytes of
marked unlisted addresses into `target_extra.json`) before trusting the marker.

**Adding an enum to a shared header can break an unrelated match.** Adding the three-member
`ped_graphic_type` enum (`civilian_0`, `character_1`, `cop_2`) to `enums.hpp`, to `Ped.hpp`, or anywhere else
`MapRenderer.cpp` ends up including, changed the code of `MapRenderer::Draw4SidedDiagonalUpLeft_4EF880`
(3306/3307). Nothing used the enum, and the other functions were unaffected. What we know:
- It is not the position, the file, the name or the line count: 12 comment lines in `enums.hpp` and a
  one-member enum (any namespace name) keep 3307; a three-member enum fails whatever it is called, and in
  either header. `crew_kind` (4 members), `pursuit_state` (5) and the renamed `cop_level_enum` went in fine.
- It also hits when the enum is reached through `Car.hpp` (`car_despawn_status`, 8 members, included from
  `Car.hpp`: `Draw4SidedDiagonalUpLeft_4EF880` and `Draw3SidedDiagonalDownRight_4EF520` fail). Keep such enums in
  their own header and include it only from the `.cpp` files, so inline code in `Car.hpp` stays numeric.
- So it looks like a symbol table / hash effect inside VC6 that depends on how many names a TU has, and
  only a function as fragile as that x87 one notices.
- Removing padding fields from `Car` in `Car.hpp` (12 unused `char_type`/`s16` pads) hit the same two
  `MapRenderer` functions, even though the layout was unchanged: the count of member names in the TU is what matters.
  After later header changes the same removal only moved `ImGuiDebugDraw`, and the pads are gone; when a shared
  header loses or gains names, check those two functions.
- Deleting the unused `ped_bit_index` enum (32 names) from `ped_flags.hpp` hits the same two functions once
  `ped_flag_mask` was already gone, so it stays, unused, with a comment.
- `enums.hpp` has no slack either way: one name more or less there changes `ImGuiDebugDraw` (no marker, but the
  exe is no longer byte-identical), and one more also changes `Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0`.
  Renames are safe; new names go in their own header, like `car_shop_type.hpp`.
- The fix is to keep the enum out of every header `MapRenderer.cpp` includes: `ped_graphic_type.hpp` is a
  small header included only by the .cpp files that use it.
- A member function added to `sound_obj` (whatever its name) changes `ImGuiDebugDraw` as well: a few loads of ImGui
  import pointers swap registers and one block gets a jump and a load more. Members can't move to another header, so
  `sound_obj::DeinitializeAudio_419E50` went in with that change.
- It is the declaration count, not the names: renaming a member (any length) or reusing an existing identifier is
  safe, while a member, an enumerator or one pad more or less counts the same. Recovering `sound_obj`'s vocals entry and
  radio emitters as real members drops 15 declarations: 15 dummy enumerators gave back identical PEs, 14 or 16 didn't,
  so that layout went in with an `ImGuiDebugDraw` change (exe and DLLs, nothing outside `ImGuiDebug.cpp`).
After adding any enum or constants to a widely included header, run the whole `build.py` (not just
`--single_cpp`), and if a far-away function fails, move the addition into its own header.

**`WIP_IMPLEMENTED` and `NOT_IMPLEMENTED` add code.** The macros inject a static flag and a
logging `call` into the function body, so a function containing one can never match. Remove
the line (or compile it out locally) before comparing. Several WIP functions were already
matching apart from this, for example `Crane::TargetTransporter_47F7F0` and
`CarPhysics::DispatchCollision_55CA70`.

**`MATCH_FUNC` is only checked if the address is in `og_function_data_v105.csv`.** Functions
whose address is missing from the csv are silently skipped by `compare_all_functions.py`.
Some of those claimed matches were wrong (`Frontend::DrawLoading_4AD0D0`, `Frontend::DrawDeletePlayerDialog_4ADDE0`).
When you add a function that isn't in the csv (for example one split out of a thunk, see
below), add a row for it: name, address, file offset (address - 0x400000) and size up to the
final `ret`, excluding padding and any jump table after the code.

**The asm normaliser has blind spots.** `post_process_asm.py` replaces absolute addresses so
relocated code compares equal. It used to miss x87 memory operands (`fildl 0x6F633C`),
`and`/`or`/`xor` memory operands, and it crashed on instructions without operands
(`pushaw`). Those are fixed, but if a function looks identical by eye and still fails, check
whether the normaliser handles every instruction in it. `MapRenderer::ProjectVertBottom_4EAEA0` carried a
comment blaming "wrong global offsets" for years when it was this.

**The normaliser also hides real differences.** It renames call targets and globals in
order of first use, so calling the wrong function or touching the wrong global can still
pass. Before promoting, check calls and globals resolve to the same things (objdiff does
this). Examples it would not catch on its own: `Player::Hud_Controls_565890` called
`DoBrianTest_42D870` on the wrong global object, and `Car::DetachTrailer_442760` pushed
onto the pool's free list instead of the active list.

**Jump table data isn't compared either.** The tables after the code (and the byte index tables of
merged cases) are left out, so a `case` label that sends a value to the wrong block still matches.
`Ped::Deallocate_45EB60` had `case guard` (28) on the walking-cop counter, where the original's index table
sends 29 (`walking_guard_29`) there; the port branch's replay state check found it as a game
difference. When a switch's case values are guesses, read the tables (`objdump -s` at the table address).
`Scripts/bin_comp/check_match_refs.py` does that for every MATCH function after a build: same globals and
callees at the same instructions (mapped to 10.5.exe addresses), and the same block for each switch value.
Its first run found eight such functions, among them swapped `<`/`>` in two script compare ops
(`ScriptThread::SCRCMD_I_OP_S_507110`) and two constants swapped between cases (`Char::sub_54C090`).
Run it before promoting a function with a switch or similar-looking globals.

**Forward `jmp` targets inside the function are renamed too.** A `jmp` into the middle of another block
(a cross-jump) shows as `jmp stable_name_N`, so a candidate that jumps into the *wrong* identical-looking
block still scores 0. In `sound_obj::ProcessOtherObjects_41F520`, giving the fire case volume 85 made VC6
cross-jump it into the 13/14 block (volume 85) instead of the 4/12 block (volume 50) the original uses, and
`quick_score.sh` reported 0 while the game logic (fire volume) was wrong. When a near miss turns into a 0 by
changing a constant, read the raw jump offsets (`compare_target_asm.py --raw`, objdiff) before believing it.

A different `stable_name` number on a global load usually means the source reads the wrong global.
Check that before chasing register allocation: `PublicTransport::SetupTrainAndBusStops_5794B0`
read `kFpOne_6FF07C` where the original reads `kFpHalf_6FEEE8`, and matched once fixed.
`Scripts/bin_comp/compare_globals.py` lists such pairs for every WIP, and
`compare_callees_multiset.py` lists calls the original makes that ours doesn't (it found the missing
reload block in `Weapon::throwable_5DDFC0`). See docs/permuter.md, "Related tools", for those and
for `Scripts/quick_score.sh` (score one function without touching `build_vc6/`) and
`Scripts/bin_comp/show_96f.py` (9.6f version of a function and its callees).

A case found this way: in `ParticleManager::EmitFireTruckSprayParticle_53FAE0` the asm matched
with `kFpTen_6FD508 * kFpOne64th_6FD554` while the original multiplies `kFpOne64th_6FD554 * kFpTen_6FD508`
(the two globals were swapped, the instructions identical). Comparing the referenced
globals per instruction catches this.

**Single-operand memory instructions weren't normalised.** `divl 0x705334` kept its raw
address, so dividing by a global could never match. `div`/`idiv`/`mul`/`neg`/`not` are now
handled. A `target_asm.json` dumped before that fix still has the old `pp` text, so recompute
`pp` with the current `post_process_asm.py` when one of those instructions is involved
(`ConvertCycleCount_5BEED0`).

**Some `MATCH_FUNC`s were never verified.** `sound_obj::sound_obj` (0x419CD0) and
`Frontend::DrawLoading_4AD0D0`/`DrawDeletePlayerDialog_4ADDE0` have no csv row. Checked against the raw bytes in
`target_extra.json`, they are at 0.987, 0.957 and 0.931, so they're not matches.
`sound_obj::Release_41A290` and `Char::IsThreatToSearchingPed_553330` were real matches and
now have rows.

**EH unwind funclets are not verified, and a local's name can move them.** In
`Object::IntegrateMovementAndCollisions_523BF0`, renaming the `Ang16` declared first (`unk_angle`) to
`prev_angle`, `last_angle` or `a` moved the unused `Fix16_Point point2` from `-0x1c(%ebp)` to `-0x20(%ebp)`;
`prev_rotation`, `saved_angle` or `angle0` keep it. The body never touches point2, so only the `lea` in its
unwind funclet (after the CRT in `.text`) changes, and neither the verifier nor `compare_builds.py` looks there;
a byte compare of the whole exe does. The unwind maps already differ there: for EH states 0 and 1 the
original destroys `-0x44` then `-0x14`, ours `-0x14` then `-0x1c`.

**Out-of-line operator copies are checked by address (`inline_aliases.csv`).** Past the inline budget VC6
calls its own COMDAT copy of an inline (`??DFix16`), another symbol than our marked copy
(`Multiply_408680`) of the same original function. `Scripts/bin_comp/inline_aliases.csv` maps such a COMDAT
to the original address: `compare_all_functions.py` checks the COMDAT's code against 10.5.exe like a
`MATCH_FUNC`, and compares every call to that address by identity, so a function may call the COMDAT, the
marked copy or both, and 10.5.exe must call exactly that function there. Other calls are still named by first
use: a COMDAT without a row matches whatever the original calls consistently, and calling it next to another
copy of the same original fails. A row only fits an inline with one out-of-line copy in 10.5.exe (not
`Fix16(s32)`: 0x41B480, 0x4369F0 and 0x4926F0).

**Literals can be renumbered too.** The normaliser can turn literals such as `$0x68` into
`stable_name_N`, so one added or removed call renumbers them and the score jumps without a real
change; count the real differing lines (`Camera::ApplyCarVelocityCameraOffset_436200`).

**csv sizes can stop at a call.** When a function ends in a call such as `FatalError_4A38C0`,
the csv size (and so the target asm) can be cut off right after it, although the real epilogue
follows. A missing epilogue in the target doesn't mean the callee is `noreturn`
(`NetPlay::DecodeReceivedPacket_51F210`).

**Target jumps can be near where short would reach.** `target_asm.json` can show a 6-byte
`jcc` where a 2-byte one would do; don't read a layout difference into that alone.

**A build that hangs after "Built target" while the permuter runs.** Wine starts
`explorer.exe /desktop` on demand. When a build happens to start it, it inherits `build.py`'s
output pipe, and `build.py` waits for EOF forever. Kill the `explorer.exe /desktop` process,
and the build carries on with correct results.

## Control flow and layout

**`if (flag) call(); return flag;` after an if/else, not a call in each branch.** With one shared
tail, VC6 keeps the flag in a dead parameter slot and reloads it, and pushes `ebx`/`edi` late, as
in `Ped::HandlePickupCollision_45DE80`. A call plus `return 1` in each branch lets it propagate
the constant instead.

**`||` of a range test and an equality follows the grouping.** `(s >= 7 && s <= 8) || s == 11`
and `s >= 7 && (s <= 8 || s == 11)` are the same logic but branch differently: in the second the
`jl` on `cmp $7` skips the `== 11` test (`sound_obj::ChooseRadioEmitterForVehicle_57E6C0`).

**Case bodies are laid out in source order.** If the original's `mov $N,%eax; ret` blocks come
in a different order from yours, reorder the `case` groups to match (`sub_417AC0`,
`sub_417BA0`, `GetExplosionTypeForWallSide_528E00`).

**A small switch lowered to a `sub`/`dec` chain ignores the case source order, but inlining doesn't.**
`ScriptThread::GetSpeed_50E190` has three cases (0xCE, 0xCF, 0xD1) that VC6 turns into
`sub $0xCE; je; dec; je; sub $2; jne`. Its block layout (0xD1, then 0xCF, then 0xCE) came out the
same for every source order of the cases. The inline budget walk does follow the source order,
though, and only ascending order (0xCE, 0xCF, 0xD1) gave the original's cut-offs: `GetLength_41E260`
called out of line (0x453590) in the first case and inlined in the second. So with a compare-chain
switch, the case order is a free knob for inline problems (check the cut-offs with
`Scripts/inline_budget/inl.sh`).

**9.6f calling a helper's insides directly means there was no helper.** 9.6f is built with `/Ob0`, so any inline
helper in the source shows up there as a call. `PublicTransport::PublicTransportService_57A7A0` used a file-local
`IsTrainAtZone(pTrain, pZone)` inline; 9.6f instead calls `Fix16::to_int` twice and compares, right in the function.
Writing the two `(u8)...ToInt() == zone.x && ... == zone.y` tests out at each of the four sites took 10.5 from 106 to
a match (the helper's extra inline sites and its return-value join changed the block layout).

**Match against 9.6f first, then fix the x87 windows.** `CarPhysics::ShowPhysicsDebug_559430` was 8 lines
off (a `lea 0x818(%eax),%ecx` placed before or after the `DisplayText_5D1F50` pushes). 9.6f showed the theta
text helper is an `Ang16` member (thiscall), which gave a 9.6f score of 0. `regsearch.py` then said window 2
was 17 nodes short: each `Fix16`-to-double conversion is the 9.6f member `to_float_410BA0` with doubled
parentheses (`return ((mValue / 16384.0));`, two no-op nodes per call, 8 calls), plus one pair around the
theta text's `(rValue * 0.25)`. Since VC7 ignores the parentheses, 9.6f settles the calls and VC6's window
breaks settle the parentheses. Both helpers are declared in the shared header and defined in the .cpp,
which changed no other function.

**One shared `return true` block comes from nesting, not early returns.** In an EH-frame
function VC6 gives every `return` its own epilogue copy. If several failure checks in the
original all `je` to one `mov $1,%al` epilogue, nest the success path and put one `return true`
at the end. For example, `if (a && b) { ...; if (z < limit) { ...; return 0; } } return true;`
(`Particle_4C::UpdateDirectedBurst_state_13_14_36_539480`, 0.420 -> 0.453). When the original
repeats the epilogue after each check, early returns are right (`Particle_4C::UpdateCircularBurst_state_5_539890`).

**A one-case `switch` gives `mov/dec/jne`.** `if (notify == 1)` compiles to `cmpl $1,mem`;
`switch (notify) { case 1: ... }` loads the value and tests it with `dec %eax; jne`. Use
the switch form when the original has the load and `dec`
(`NetUi::OnWmCommand_519FE0`).

**A redundant null test that VC6 doesn't fold.** The original tests the driver twice in a
row (`cmp %ebx,%ecx; je; cmp %ebx,0x15C(%ecx); je; cmp %ebx,%ecx; jne`). Testing the same
local twice folds away. Reloading the pointer through another path keeps the second test:
`if (pCar->IsDrivenByPlayer_4118D0()) { if (!pTrain->field_C_carriages[0]->field_54_driver) ...`.
VC6 CSEs the load into the same register but doesn't thread the branch
(`PublicTransport::PublicTransportService_57A7A0`).

**Invert an `if`/`else` to let a case share a block with a later case.** In
`Police::UpdatePursuitTargets_56FBD0`, case 0's `field_8_state = 3` is a `jne` into an identical block in
case 5. With `if (n) { state = 3; } else { ... }`, VC6 kept its own copy. With
`if (!n) { ... } else { state = 3; }`, the block moves to the end and merges (0.690 -> 0.802).

**Case groups out of numeric order.** The same function lays out state 5 before state 4, and
the case's own `if`/`else` follows the source too (`if (occ != 43) { angle } else { reset }`
in `Char::HandlePedCollision_548BD0`). Read the jump table targets in address order to get
the source order of the cases.

**A countdown that returns goes in the `else`.** In `sound_obj::ProcessEffectOnlyObject_41E850`,
each "play only now and then" case is `cmpw $0,w; jne <far>`, then the reload and a fall
through to the code after the switch. The `w--; return` blocks come at the very end of the
function. `if (w) { w--; return; } w = ...;` laid the decrement inline (0.716). With
`if (!w) { w = ...; } else { w--; return; }` the layout matched (0.907).

**Loops that count down separately.** `mov $0x5A0,%edi ... dec %edi; jne`, with the array
walked by pointer and the value counter kept in memory, is
`for (s32 i = 1440; i != 0; i--) { ...arg...; arg++; p++; }`. A `for (i = 0; i < 1440; i++)`
gives a pointer compare against the end (`cmp $end,%esi`), and a separate up-counter gets merged
with `arg` (`arc_tan_table_init_4052D0`).

**Two constant `fmul`s need two statements.** `i * 3.141592654 * (1.0 / 720.0)` folds into one
`fmull`. `f64 r = i * 3.141592654; ... tan(r * 0.001388888888888889)` keeps the two
(`arc_tan_table_init_4052D0`).

**`if/else` around a call vs a ternary argument.** `f(x == 0 ? 1 : 0)` gives `sete`, but
two `push`es that branch to one `call` come from `if (x == 0) f(1); else f(0);`
(`PedGroup::RemovePed_4C9970`).

**Merged `case` labels give a byte index table.** The original often has one jump table
entry per case, so write each case out.

**VC6 copies a small shared tail into both branches.** If both branches of an `if/else` end
with the same call and the original has that call twice, write it once after the `if/else`,
not in each branch. VC6 duplicates it, and it pops the callee-saved registers the
branches used before the copies (`Net_Send_Our_Inputs_4DACB0`: two `SendToAll_521B20`
calls in the asm, one in the source).

**How VC6 copies and merges block tails** (C2 traced with DynamoRIO). All of it runs after register allocation and before scheduling, epilogue included, and
compares exact instructions (opcode, operands, physical registers):
- FlowOpts (C2 `0x1072fa19`) cross-jumps a `jmp L` into the code that falls into L when any run of
  instructions before both matches; no size limit. The fall-through copy is kept.
- Two `jmp L` with identical tails (`0x1072f529`/`0x1073049c`) merge only if one side's matched run covers
  a whole block, or the merged run plus the jmp is over 20 bytes. The later copy in layout is kept, unless
  only the earlier one is a whole block (so a jump target / else arm can lose its copy).
- Then dupB (`0x10726a33`) copies every block reached by a `jmp`, up to its ret or jmp and including pops,
  EH restore and `ret N`, in place of the jump when it is **<= 20 encoded bytes**. Conditional jumps are
  never retargeted, so a failure branch keeps pointing at wherever the exit block ended up.
- The byte count of a `[esp+x]` operand includes its SIB byte only if the previously compiled function was
  FPO (C2 globals `0x107ac384/388`, set after each function is scheduled). A naked or inline-asm function
  clears them. Our naked `Marker_<addr>` used to be compiled just before every function, so every
  `[esp+x]` was undercounted and VC6 copied blocks the original jumped to. The empty `Marker_<addr>_fpo()`
  in `Function.hpp` restores the original's state (13 functions matched with it, most unchanged source).

Practical rule: a shared tail of <= 20 bytes is copied, a bigger one is jumped to. To make two cases share
a tail, give them identical statement order (`UpdateCircularBurst_state_5_539890`). Plain early returns
are fine (`PointInsideRotatedBounds_5A1490`); the old `char_type` result trick is no longer needed.

Which copy survives a tail merge can depend on how the copies are reached: VC6 merged a duplicate
tail into the earlier copy when the later ones were jump targets (else branches), into the later one
when they were fall-through (`ManageTrafficCarDirection_448CE0`, the `ClearSteeringIfTurning_4538B0` path). Not universal.

More on which copy survives (from `TrafficSpawner::SpawnTrafficCar_582480`): when one of two identical tails is a whole
block starting at a label (an else arm), that copy is dropped and its label retargeted into the other one,
wherever they are; with both whole, the later copy survives.

Which copy survives can also depend on how the cases leave the switch. In `CarAI::DetectCarAhead_44D1D0` the four
direction cases end with identical probe tails (`mov %eax,0x14(%ecx) ... call FindNearestSpriteOfType; test; jne
ret; jmp tail`). With `break` VC6 keeps the west copy (the last, the one falling into the code after the switch)
and jumps the others into it; the original keeps the north copy (the first). Ending every case with `goto tail;`
(the label on the first statement after the switch, which is where `break` goes anyway) keeps the first copy and
gave the original's layout in both of its switches (150 -> 16). The same `goto` changed nothing in
`TrafficSpawner::SpawnTrafficCar_582480` (two else-arm copies, no `default: return;` in that switch) or for the two
`SetGoStraight(); return;` tails of `CarAI::FollowRoadDirection_44A1F0`, so it is not a general "keep the first copy" switch.

Merging is of the final machine code, so a block that would merge can be kept apart by its exit. In
`CarThreadTriggers::CheckThreadTrigger_5C8780` case 7's ped body is byte for byte case 6's, but ours ends it with a copy of the 2-instruction
exit block (`mov pSprite,%edi; mov %ebp,0x14(%esi); jmp tail`) while case 6's arm falls into that exit block, and
the two are then never merged; the original has case 7 as `cmp; jne exit; jmp <case 6 body>`. Changing the body's
locals (a `pCmd` local in one copy only) moves the registers and only the matching suffix merges.

dupB has a first loop before the copying one: a forward `jmp L`, where the block before `L` ends in a jmp or
ret, gets the block at `L` (up to its ret or jmp) moved in place of the jump. That is how an exit block ends
up in the middle of a function with the code after it copying it (`Ped::PunchChar_467FD0`; the unmatched
`HandleTrainStationSound_414710` and `AmbulanceTask::UpdateState_4FB330` look like it too). C2's block layout already puts a
jmp-ending else arm right before its target, so this needs a cross-jump (FlowOpts) to leave a block like that.

Switch bodies lowered to a `sub/dec; je` chain are laid out (and ordered in the IL) as default first, then the
cases by value descending, whatever the source order; a jump-table switch keeps the source order. So for a chain
switch the lowest case's last block always sits right before the function's exit block, and no case order, `break`
vs `return`, early return, `do {} while (0)`, dead code after the switch or extra low case label moves the exit
(all tried on `AmbulanceTask::UpdateState_4FB330`, where the original's `jle` goes to an earlier exit copy and the
block falls into its own copy; an if/else chain or a jump-table switch gives that shape at once).

**A loop latch of the form `jcc top; jmp tail` only comes from loop rotation.** The reverse-postorder pass
(`0x10706181`, `Scripts/flowopt/README.md`) canonicalises every loop so that the back edge is an unconditional
`jmp`: a `do {} while (c)` latch (`jcc(c)->top; jmp/fall tail`) or an `if (c) goto top` is inverted to
`jcc(!c)->tail; jmp top` (with a `jmp tail` stub when the tail is not adjacent), and `if (!c) goto tail; (jmp top)`
is kept as written. Only a rotated `for`/`while` test is created after that: the header's test is copied in front
of the loop as the guard (`cmp $1,%edi; jl tail`, a2_ = 1 folded) and replaces the latch's `jmp top`, giving
`inc; cmp; jle top; jmp tail`. So `jle top; jmp tail` means a `for`/`while` loop in the source, never a do-while
or an `if (++i > n) goto` (`Object::IntegrateHorizontalMovementAndCollisions_524630`).

**The tail of a `for`/`while` loop is laid out last unless something is visited before it.** The DFS takes the
header's exit edge first, so the code after the loop finishes first and lands at the end of the function, and the
loop-sinking pass puts every out-of-loop run (hit blocks and the code they `goto`) between the latch and it. When
the original has the loop's exit code *before* a block that the loop body jumps to (the no-hit tail between the
hit stubs and the half-step loop in 0x524630), that block was reached first through a dead edge: a `while (1)`
around the `for` with the `goto` target after it (`while (1) { for (...) { ... goto LABEL_48; } tail; return; }
LABEL_48:`) visits LABEL_48 from the never-taken exit test before the `for`'s own exit, and the dead test is
folded away afterwards. `for (;;)` has no such test and does not work; `if (1)` does. A `break` instead of the
`goto` or putting the tail inside `if (t < 1) { LABEL_56: ... }` (visited from the latch) give the right layout but
the inverted latch, since the real test then no longer rotates.

**Cross-jumping keeps the copy whose jump was generated last** (reversed from C2; tools and the full rules in
`Scripts/flowopt/README.md`). The pass runs after register allocation and before scheduling, per join label.
The unconditional jumps to the label are kept in reverse creation order. The first, normally the last copy in
the source, is the target. Each later jump's tail is compared with it, backwards in **unscheduled** order,
and **the first match of any length wins**, not the longest. Then the next jump becomes the target. Two consequences:

- Which copy survives follows the order the jumps are generated: source order, except that a `dec/je` chain
  switch generates its cases in value order, and inner `break`s threaded through an outer `break` end up just
  ahead of it. `Map_0x370::ClassifyArrowOnSlope_4E6190` only differs in this: forcing the reverse order in the patched C2 makes it
  match exactly.
- A pair merges or not depending on its last statements in **source** order. The scheduler can reorder them
  afterwards, so a store order that looks identical in the binary may not have been at cross-jump time.
  In `ProcessOtherObjects_41F520` with the original 13/14 order, fire is compared with 13/14 before 4/12 and
  merges there. Forcing 4/12's `break` ahead of 13/14's in the list gives score 0, but with one `jmp` into the
  wrong copy (`jumps.py`), so that order is close but not the original's.

**A switch range that runs past the last real case.** If the index table covers values
that all go to `default`, a case at the top of the range exists in the source but does
nothing. An empty `case N: break;` is dropped, even with an explicit `default`. A dead
store in it keeps the range (`sound_obj::HandleTruckCorneringAudio_417FD0`, case 86).

**A case that only returns is dropped from the table.** VC6 removes a `case` whose body is
identical to `default`, which shrinks the switch range (`cmp $0x53` instead of `cmp $0x57`).
A dead store in that case keeps it in the table:

```cpp
case car_model_enum::none:
    car_name_word = 111; // dead store, keeps 'none' as its own table entry
    return;
default:
    return;
```

(`sound_obj::GenerateRadioVehicleDescription_426F20`, checked against the original jump and
index tables byte for byte.)

**Identical case bodies in two switches get merged** into the one that falls through to the
shared return (the last case of the later switch), so case order decides which copy survives.

**Cases matching `default` still need their own `case`.** A case whose body is the same as
`default` is dropped from the jump table unless it is written out. When the original table has
an entry for it, keep the case and put it where the original lays it out
(`ReturnAngleFromRoadDirection_4F7940`, `ObjectTypeToWeaponType_443CB0`). Register choice
(`cx` vs `dx`) across case blocks also follows the source order of the cases, and so does the
register rotation in a shared tail: moving the ped case after the object and car cases matched
`Object::UpdateMovementAndEffects_527070` (permuter `reorder_cases`).

**A statement duplicated in both branches is hoisted after the test.** If the original
schedules a store between `test` and `je` (`mov byte,%al; test %al,%al; mov ..; mov ..,(..); je`),
write the store at the top of both the `if` and the `else` block rather than once before the
`if` (`Object::HandleSpriteGroundAndCollisionSimple_523770`). The hoisted value can then share a
register with one computed for the condition: `a2_ = a2;` at the top of both branches put it in `ebx` with
the half constant in `CarPhysics::UpdateZPosition_55B4F0`.
Reversed from C2 (`Scripts/flowopt/README.md`): the hoist is FlowOpts' head merge (`0x1072F221`), after register
allocation, and it inserts the common leading instructions **directly before the `jcc`**, never above the compare.
A byte or word test of a memory operand has already been split into `mov al,mem; test al,al` by then (pass
`0x10723BFD`, when a register is free at the compare), and that load's dependence on `eax` keeps it first.
So a store or load the original has *above* the condition's `mov al` can't come from this hoist: it was before
the `if` in the source.

**`if/else` block order follows the condition.** The `then` block is usually laid out first.
If the original has your `else` block first, invert the condition and swap the blocks
(`Car::GetMaxTurnRate_440510`, `GetDamageMultiplier_45CF90`, `Ang16::SnapToAng4_405640`). VC6 sometimes normalises
both spellings to the same code, in which case this won't help (`Ped::ProcessInternalObjective_463FB0`).

**`je tail; jmp next`** for an `if/else` whose branches share a tail comes from a `goto`.
In `ScriptManager::ClearWeaponHitFlag_512BA0`/`RecordWeaponHit_512C00`, early `continue`/`return`, the body
written in both branches, a ternary condition and an inline helper all failed to produce it.

The `goto` entries in this file were only kept after `goto`-free forms had been tried (see the
`goto` rule in `CLAUDE.md`). Try restructuring first. Plain returns or a flag sometimes give
the same code (`NetPlay::WaitForPlayersSync_5213E0`, `PedGroup::CoordinateGroupCarEntry_4C9F00`).

**`return a <= b` vs branches.** `return a <= b;` gives `xor eax,eax; cmp; setle al`. If the
original has `setle al` without the `xor`, write it as `if (a <= b) return true; return false;`
(`Ang16::IsAngleAhead_405C60`). The reverse also happens: branching `return 1`/`return 0`
code in the original may need an explicit `if` with `return true`/`return false`
(`sound_obj::IsTrainOrBoxcar_57F120`).

**Loop shape.** If the original re-reads `next` through the current node (`mov 0xC(%ecx),%eax`
where yours uses the loop variable's register), walk a single pointer:

```cpp
for (v3 = head; v3->next && v3->next->key < k; v3 = v3->next) {}
```

(`RouteFinder::InsertIntoOpenList_589420`, `Hud_Brief::AllocBrief_5D33F0`.)

**A jump table whose default lands on a case block.** VC6 builds a table only from four
explicit cases. `case 4: default:` counts as three cases plus a default, so you get a
`dec`/`je` chain. If the table entry for one case equals the `ja` default target, write that
case out with its own `return` and put the same `return` after the switch, so the two blocks
tail-merge. Case order in the source still sets the `cx`/`dx` alternation between blocks, even
when the case lands last in the layout. The permuter found `case 4` first (`GetHeadingForDoorFace_5345E0`).

**A `switch` whose cases all return the same value still loads the operand.** A stray
`mov 0x28(%ecx),%ecx` with no compare after it comes from `switch (field_28_state)` where every case
does `return true`: VC6 drops the compares and keeps the load (`EmergencyCrew::PedIsValid_5CBC60`; the case
values are a guess).

**Two returns can turn branchless.** `if (ok) return x; return 0;` came out as `neg/sbb/not/and`. The
original's `test/je` with two epilogues came from setting `x = 0` on the failure path and returning `x`
once (`Registry::Get_Int_Setting_5874E0`). Likewise one result set in an if/else and a single shared
`return result + rng();` matched `Generator::next_cycle_4C1AB0`, where two returns didn't. A shared
`return ptr;` after `ptr = NULL` gives `xor eax,eax; mov %al,global`, a separate `return NULL` gives
`movb $0` (`Weapon::spawn_bullet_5DCF60`).

**`if (a > b) {...} else if (a < b) {...}`, not nested `<=`/`<`.** Same compares, different block order
(`CarPhysics::SyncZWithTrailer_55B3F0`).

**A function can tail call a chunk that isn't in the function list.** `Ped::BecomeDummyOnPlayerDisconnect_470300`
ends in a jump into code at 0x43AA20 that IDA counts as a chunk of another function. It is written as its own
method (`Car::SetDummyControl_43AA20`, no marker since 0x43AA20 isn't in `og_function_data_v105.csv`), called in tail
position. `Hud::UpdatePauseSection_5D69C0` is the thunk form of the same thing (`add $0x2A1C,%ecx; jmp
0x5D6300`): the body moved to `Hud_PauseScreen::UpdatePauseSection_5D6300`, which is unverified for the same reason.

**`test; je L; jne end; L:` comes from `(a & m) == 0 || (b & m) == 0` with `a == b`.** When both
operands are the same value in one register, VC6 merges the two tests but keeps both branches, so the `je`
lands right after the following `jne`. In `InputRecorder_67F8B0::get_input_bits_4CEAC0`, `a` is `saved_input`,
which equals `*control_status` there. `&&`, a one-case `switch` or an inline helper all fold it away.

**Insert-into-list blocks follow the source order of the cases.** `Hud_Brief::SetHudBrief_5D3F10` matched
with the blocks in the original's order (empty list, insert by priority, replace current), a single walking
pointer as in 9.6f, and the tests reading the field directly: a function-scope iterator local swapped
`eax`/`ecx` everywhere.

**`Fix16::Abs` can merge two epilogues the original keeps.** The inline let VC6 merge the two sign cases
into one store; `if (v.mValue > 0) return v; return -v;` written out keeps one epilogue per case, as the
original has (`CarPhysics::vec_len_552DE0`).

**Using the result of `+=` in a compare gives copy-then-compare.** `if ((ypos += gap) > X) break;` reproduced
the original's loop shape in `Frontend::ManageCredits_4B7A10` (with the `u16` timer/index fields).

**`if (n) { do {...} while (n); test }` skips a post-loop test for an empty loop.** A plain `for` inside an
`if` doesn't give the original's layout (`PedGroup::FindNearestOtherMember_4CAE80`). There, reading one
operand through an inline getter (`get_cam_x()`) and the other directly also set the load order of `a - b`.

**A goto loop that returns the same value from several places is a `for` with `continue`.** That gave the
shared `return 10` in `BonusTracker::FindMatchingRule_431EC0` (which also read the wrong field before).

**Search loops that return a pointer or NULL were inline helpers.** When the original tests `&array[i] == NULL`
and gives every `return false` its own epilogue, write each search as a file-local inline that returns the
found item or NULL. Open-coded loops make VC6 send all the returns to one shared block
(`Police::TryAssignCarCrewToCriminal_5707B0`).

**`return a < N;` per case vs a bool local.** Returning the comparison in each case gives
`xor eax; mov field,edx; cmp; setl`; setting a bool local gives `cmpl $N,mem; setl` with no `xor`
(`CarManager::CanAllocateCarOfKind_446930`, cases in the original block order).

**A pointer local can block cross-jumping.** In `ExplosionPool::Allocate_543800` a `p = &arr[idx]` local
changed the registers of two identical init blocks so VC6 no longer merged them; indexing `arr[idx]`
at each use gave the original's single merged block.

**Merge repeated stores into one condition.** Nested if/else arms that repeat the same stores, written
as one `||` condition as in 9.6f, fixed an `ebx`/`ebp` swap (`SpriteTree::AddSprite_5C5CF0`).

**`if (a || b)` through a `bool` local.** Written directly, VC6 laid the branches out inverted; computing
`bool aligned = ...; if (aligned)` first gave the original layout (`CarPhysics::HandleUserInputs_55A860`,
which also inlines `IsVelocityAlignedWithHeading_40F840` and, inside it, `Fix16_Point::atan2_40ACD0`).

- **An empty case changes how a sparse switch is lowered, and with it the register rotation** (`FatalDXError_4A3CF0`).
  The original has `case DI_OK: break;` (its jump table entry goes straight to the `ret`). Without it, VC6 splits
  the case values differently and uses compares instead of a byte-indexed table for one dense range. The bodies are
  identical, but the table code takes a register, so every later case gets the next pair of the rotation
  (`eax/ecx`, `edx/eax`, `ecx/edx`). That changes which cases match the default's tail and get cross-jumped into
  it (`push msg; jmp`). When cross-jumps land on every third case but shifted, check the jump tables for entries that
  go to the exit: they are cases with an empty body.

## Types and signedness

**A 2-byte global defined in the same file loads as 32 bits.** With the `DEFINE_GLOBAL` of an
`Ang16`/`s16`/`u16` global in the function's own .cpp, VC6 can load it with a 32-bit `mov` and
add it with `lea`, where the original has a 16-bit `mov`/`add`. With only an `EXTERN_GLOBAL` in
that file it emits the original's code, so move the definition to another .cpp that uses it
(`kAng180_6FD3EE` moved from `Explosion.cpp` to `Particle_4C.cpp`: `Explosion::EmitFireTrail_3_12_540D30`
181 -> 32 lines). It can go the other way too (`gFaceCollisionMask_6F6002` and `kAng180_676772`
had to move *into* `sprite.cpp`), so compare the load width in the target first.
The move can also fix the order in which globals are reloaded after a call, not only the load
width: moving `gBlockLeft_6F62F6`/`gBlockRight_6F63C6` to `map_0x370.cpp` matched all nine
`MapRenderer::DrawPartialBlock*` functions. Try each global separately: there, moving
`gBlockTop` changed nothing and moving `gBlockBottom` made it worse.
A zero-extended `u16` shows it as `mov %ecx, g; and $0xFFFF,%ecx` (definition in view) against the
original's `xor %ecx,%ecx; mov g,%cx` (`gCdCheckFileCount_6252E0`, defined in `file.cpp` for the
`CheckCdFile_4B80F0` copies in `Frontend.cpp`).

**A masked `!=` compiles to the xor the decompiler shows.** VC6 emits `xor; test $mask` for
`(a & mask) != (b & mask)`, so IDA's `((a ^ b) & mask) != 0` can be written as the comparison. Keep any
byte casts the xor form had: `CanCarCollideWithSprite_43AAF0` matches with `((u8)a & m) != ((u8)b & m)` and
gets other registers without them (`save_replay_inputs_4CED00` needed no cast).

**`cmp $0xFFFF,%di` with a 16-bit immediate means a `u16` compared with `0xFFFF`.** `s16 x; x != -1`
encodes the constant as a sign-extended byte (`66 83 ff ff`, 4 bytes); `u16 x; x != 0xFFFF` uses the
full imm16 (`66 81 ff ff ff`, 5 bytes). Both disassemble to the same text, so the only visible symptom
is every later jump target off by one byte. Look at the raw bytes when that happens
(`Sprite::Draw_59EFF0`, the two `Delta_48F8B0` results; `cmp $0xFFFF,%ax` is `66 3d ff ff` either way).

**A flag returned with no `setne` is a `char_type` local, or a `bool` one fed only by `bool` values.**
Any `char` to `bool` conversion on the way (a `char` local returned as `bool`, or a `bool` local set
from a `char_type` call) makes VC6 normalise the value: `Sprite::CheckSpriteMovementRegion_5A2500`
changes with a `bool` flag because the flag comes from the `char_type` `IsMovementRegionBlocked_4E4460`.
With a `bool` local whose sources are all `bool`, the code is the same as with `char_type` throughout
(`Ped::HandlePickupCollision_45DE80`).

**`int` and `long` compile the same; only the symbol changes.** Under VC6 both are 32 bits, and
`int`/`long` (and `unsigned int`/`unsigned long`) give identical code for division, shifts,
compares and multiplies. The mangled name does differ (`H`/`J`, `I`/`K`), which matters for a
declaration's signature but not for a local. So a permuter `local_type` candidate that only swaps
`int` for `long` scores the same and changes nothing: keep the codebase's `s32`/`u32`.

**`jae`/`jb` vs `jge`/`jl` means unsigned vs signed.** Fix the field or parameter type, not the
comparison (`RouteSearchNode::field_2` is `u16`).

**`test al,al; jbe`** on a byte means `if (x > 0)` with an unsigned `x`, not `if (x)`
(`Cooldown_4236C0`).

**`mov mem,%edx; and $1,%edx; cmp $1,%dl` is `(x & 1) == 1` with no cast.** A `(u8)` or
`(char)` cast, or an inline returning `char`, narrows the load to `mov mem,%dl; and $1,%dl`.
`!(x & 1)` gives `testb $1,mem` (`sound_obj::HandlePedVoiceEvent_423080`). Likewise,
`(field_21C & 0x20) == 0x20` (`Police::UpdatePursuitTargets_56FBD0`).

**Unsigned compares on `char_type` counters.** `cmp $1,%al; jae` or `test %al,%al; ja` on a
counter field means the field is `u8`. `PolicePursuitTarget`'s `field_70`..`field_73_next_tile_y` crew counts were
`char_type`, and changing them to `u8` moved no other function.

**`and $0xFFFF,%eax` vs `movswl`** is a `u16` vs `s16` parameter (`PedManager::DoIanTest_471060`).

**Return width.** `xor al,al`/`mov $1,al` returns a byte; `xor eax,eax`/`mov $1,eax` returns
32 bits. A function whose first path returns another call's `bool` unextended while other
paths set all of `eax` is still unsolved (`Car::IsDoorLockedForPed_43B2B0`).

**`sub $C` vs `add $-C`.** `x -= 0x100;` (or `x = x - 256;`, `x += -256;`) compiles to
`sub $0x100`. `return x - 0x100;` from an inline helper gives `add $0xFFFFFF00`
(`SeqDiff` in NetPlay.cpp, `NetPlay::MakeSendData_51F420`).

**`flag ? '1' : '0'` vs `(flag != 0) + '0'`.** Storing to a `char`, the ternary gives
`setne %cl; add $0x30,%ecx` (32-bit add); the explicit bool sum gives a byte `add $0x30,%cl`
(`InputRecorder_67F8B0::AppendReplayHeader_4CDF70`).

**Adding a bool.** `setne al; add $0xE,%eax` comes from `(b != 0) + 14`, not `b + 14`
(`GetSirenSampleIdx_417B80`).

**Returning a class adds a flag local.** A zeroed stack slot (`push %ecx` and `movl $0,..(%esp)`)
in a function that returns a point means the return type has a destructor: return
`Fix16_Point`, not `Fix16_Point_POD` (`Fix16_Point::Multiply_438FE0`, `Divide_442CB0`).
A function the decomp wrote as `Fix16_Point* f(Fix16_Point* out)` usually returned by value
in the original. Return a local filled in place instead (`Char::GetRunVelocity_545580` uses
`FromPolar_41E210`).

**Passing by value vs by reference.** `mov 0x19(%edi),%al; push %eax` passes the byte;
`lea 0x19(%edi),%eax; push %eax` passes a pointer. The decomp had `gbh_DrawTriangle` and
`MapRenderer::draw_4E9EE0` taking the colour as `u8&`, which also passed a pointer to the
game's d3d dll where it expects the value.

**A u8 parameter type shows up as a missing `xor`.** Passing a `u8` field to an `s32`
parameter gives `xor %eax,%eax; mov 0x24C(%esi),%al; push %eax`, with the `xor` scheduled early. With the
parameter declared `u8` the `xor` goes and the load moves next to the push (`Ped::ExitTrainStateMachine_46D240`
calling `Car::IsStoppedWithPavementAtDoor_43B140(u8)`). A shared prototype's parameter type moves code in every
caller, so check `compare_builds` after changing one.

**A u8 stored to a stack slot and then pushed as a dword is a `u8` local.** (`sound_obj::HandleTankMovementSound_414A50`,
`Ped::IncreaseWantedLevelFromDebugKeys_46EFD0`, where the current and maximum star counts are read into u8 locals,
in that order.)

**A u8 loop index can give separate pointers and a count-down counter.** `for (u8 i = 0; i < 17; i++)`
over two `u16` arrays gives the original's two pointers plus a counter in a stack slot. An `s32` index gives
indexed addressing, and hand-written pointers merge into one pointer and a difference register
(`Player::RestorePowerUpsFromSave_5651F0`).

**A `u8` local copy of a byte field gets its own stack slot.** It is zero-extended through memory.
`s32 h = p->u8field;` instead gives `mov ebx,ebp; and $0xFF` with the byte in `bl` and no extra slot
(`Map_0x370::CloneColumnWithoutBlock_4E8370`, which also got its prologue and frame from this).

## Evaluation order and registers

**A computation ahead of a call in one expression: pass it as a by-value argument of an inline.**
In `Ratio() * turn * (v6 / k)` VC6 always calls `Ratio()` before the inlined `__alldiv`, whatever the
spelling (separate locals, `/=`, operand order). The original divides first and loads `turn` before
the division: an inline member `GetScaledTurnRatio(Fix16 scale, s32 turn) { return Ratio() * turn * scale; }`
called as `GetScaledTurnRatio(v6 / k, field_AD)` gets both, since arguments are evaluated right to
left before the inlined body (matched `CarPhysics::UpdateSteeringAngle_562560`, 44 -> 0). With the
parameters the other way round (`turn` first) the turn load moves after the division (26), and a
`const Fix16&` scale is the same as no helper (48).

**(Superseded by "How VC6 copies and merges block tails": with the FPO markers plain returns match.) A `char_type` result variable keeps the jumps to one shared EH epilogue.** In
`Sprite::PointInsideRotatedBounds_5A1490` (returns `bool`) the original ends every true path with
`mov $1,%al; jmp epilogue`. Early returns, nesting with one `return true`, or a `bool result` all
give every path its own epilogue copy (60-110 lines), but `char_type result;` set on each path and
`return result;` keeps the jumps: the `bool` conversion makes the join block more than a pure
epilogue, so VC6 doesn't copy it (4 lines left: that `test/setne` lands in the shared epilogue
instead of on the last path). `s32 result` 38-42; a `char_type` return type copies again (106).

**`and $0xFE,%al` on a bitfield word: clear the bit through a by-value helper.** VC6 only uses the
short 8-bit form when the word is in `eax`. A direct `bf.b0 = 0`, `&= ~1` or a by-reference helper put
it in `edx` (`and $-2,%edx`) after the neighbouring store; `bf = ClearBit0(bf)` with
`CompilerBitField32 ClearBit0(CompilerBitField32 bf) { bf.b0 = 0; return bf; }` loads it into `eax`
first and matched `Ped::Deallocate_45EB60`.

**Read through the pointer, not a local copy.** `lea (%eax,%ecx)` where yours gives
`lea (%ecx,%eax)`, with no other difference, can come from a local copy of `*p`
(`Fix16 t = *pTarget; ... t + k`). Using `*pTarget` directly each time fixed the operand order
in `ClampAngleAroundTarget_405E80`. The permuter found it.

**Assigning wrapper vs returning wrapper for an out-of-line by-value call.** An inline wrapper
`a = a.Multiply_408680(b);` reads the result through `%eax` (`mov (%eax),%eax`), while a wrapper
that returns the product by value copies it from its stack temporary. A direct call also reads
through eax but saves one inline expansion, which can push another helper over the inline budget.
And `x *= f` loads the factor into eax, while a product temporary
(`(__int64)x.mValue * f.mValue`) loads `x` into eax first and does `imull f`. That holds only
while `x` isn't already in a register (`CalculateRearWheelForce_5620D0` didn't move).
Both were needed in `CarPhysics::StabilizeVelocityAtSpeed_562910`.

**The destination's signedness can pick the add order.** In `field = (u32 expr) + s32 field`,
an `s32` destination adds a u32->s32 conversion, and that decides which register holds the sum
(and so the add operand order and where the store goes). No spelling of the expression moved
it; making the two destination fields `u32` matched `Map_0x370::OnModifiedMapDataLoaded_4E8C00`.
When an add's operand order won't move, check the destination field's type.

**Copy the 9.6f store order for a run of field stores.** VC6 doesn't reorder independent
stores much, so their source order shows in the scheduling. `UpdateCarRadioAudio_57E220`
matched once the second sample's stores followed 9.6f exactly (rate, volume, `Fix16(0)`
distance, pan, type). Earlier `operator=` "barrier" workarounds were no longer needed.

**A call result summed in one expression keeps its own add order.** With `rate = A(x);` in a local and
`field = rate + adj + B(y);`, VC6 adds `B()`'s result to `rate` first and `adj` last, whatever the grouping
or operand order. The original of `sound_obj::ProcessType7_Weapon_42A500` holds `B()`'s result in `ecx`,
adds `adj + rate` in `eax` and then the two: that came from writing it as one expression,
`field_20_rate = gSampManager.GetPlayBackRate_58DBF0(field_14_samp_idx) + rate_adjust +
RandomDisplacement_41A650(field_14_samp_idx);` with the `field_58_type = 20` store after it. Reading the
argument from the just-stored field instead of the `samp_idx` local was also needed: it is what lets VC6
load `field_14` for the next call (`GetLoopStart`) early, as the original does.

**A redundant self-store in a loop stops a field load from being CSE'd or hoisted.** `field = field;` at the
end of a loop body makes VC6 reload the field in the loop condition each pass (it can't reuse an earlier copy
or hoist it), and the store itself is then deleted (`MenuItem::SelectPrevHorizontalIdx_4B6390`). Like the
dead store below, it's a last-resort workaround; say so in a comment.

**A copy through a pointer to a returned temporary folds into `/=`.** `Fix16* p = &f(); x = *p; x /= d;` keeps
the `/=` order (divisor first) and reads the result late through the returned pointer
(`sound_obj::HandleCarTireScrubSound_418720`); `x = f(); x /= d;` loads it right after the call.

**A dead store can change register allocation.** In `HandlePedVoiceEvent_423080`, a repeated
`field_58_type = 20;` just before the rate store is deleted by VC6, but the sum then stays in
edi like the original. Any dead store to the sample works. 9.6f has none, so treat it as a
last-resort workaround and say so in a comment. 423080 itself no longer needs it: the one-expression
rate form above (`field_20_rate = GetPlayBackRate_58DBF0(field_14_samp_idx) + RandomDisplacement_41A650(...);`
then the type store) matches without a dead store.

**Write out `RotateVector_41FC90` with an `Ang16&`.** Taking the sprite angle as `Ang16&`
(not a copy) keeps sin in ebp and spills cos, as in `GetDoorWorldPos_43B420`. Also keep the
`old_xpos` copy and write `x*cos + y*sin`. A static inline version doesn't match.

**A tail call after a null test comes from an early return.** `test; jne L; xor al,al; ret;
L: jmp callee` is `if (!p) return 0; return p->F();`, not if/else, which puts the `jmp` elsewhere
(`Car::IsThreatToSearchingPed_43AAE0`, `Object::OnAttachedSpriteDestroyed_525100`).

**`u8 + int` passed to a `u8` parameter is added in a byte register.** An `s32` temporary keeps
the `mov cl; mov eax,ecx; add eax` shape (`Car::TurnToWreck_4436A0`).

**`Fix16(0, 0)` vs `Fix16(0)` as a by-value argument.** `Fix16(0)` goes through the
out-of-line `Fix16(s32)` ctor with stack temporaries; `Fix16(0, 0)` is an `xor` and a push
(`sound_obj::InitMusicAndCopRadio_57E960`).

**A one-case `switch` on a byte: `xor eax,eax; mov al,[x]; dec eax; jne`.** An `if (x == 1)`
gives `cmpb $1` instead (`Frontend::DrawDeletePlayerDialog_4ADDE0`).

**A `const T&` local can move its load.** `FrameProfiler::DebugDrawProfiling_4FF250` loaded the five
frame averages in the wrong order whatever the order or grouping of the sum. The fix was in an
unrelated statement above it: `const s32& polys_drawn = pGlobals[0];` instead of
`s32 polys_drawn = pGlobals[0];` defers that load, which frees the register the sum needs.
The permuter's `ref_local` pass found it (exhaustive, depth 1).

**A `const T&` local flips which operand of a `u8 - u8` loop bound is loaded first.** In
`Map_0x370::CloneColumnWithoutBlock_4E8370` every `pNew->field_0_height - pNew->field_1_offset` loop bound loaded height first
(`mov (%edx),%bl; mov 1(%edx),%al; sub %eax,%ebx`) where the original loads offset first into the scratch
register (`mov 1(%edx),%bl; mov (%edx),%al; sub %ebx,%eax`), with VC6 and VC7 agreeing on both. Casts, swapped
compares, `i + offset < height` and inline getters change nothing; any `const T&` local in scope does
(`const u8& new_height = pColumn->field_0_height` used for the stores, or a conversion temporary such as
`const s32& idx = u32_field`), two of them cancel, and the effect is limited to the block the reference is
declared in (a function-scope one also flipped a later loop that was already right). See the `const T&` entries
above for the same mechanism moving loads and slots.

**Both calls run, first result kept: `b = f(); b |= g();`.** When the original calls both
helpers and keeps the first result in a byte register, `f() || g()` short-circuits and a single
`f() | g()` defers the first compare. Two statements match (`Sprite::ShrinkSprite_59E390`).

**`Fix16(u8)` delays the shift.** With the `Fix16(u8)` constructor VC6 keeps the u8 around and
shifts at the use; `Fix16(v << 14, 0)` shifts at once like the original (`Car::CarShrinkSprite_43DC80`).

**Declaration order of `Fix16` locals picks which product goes first.** In `Trailer::GetHitchPosition_407BD0`
swapping the operands of `+` didn't change the multiply order, declaring `cos` before `sin` did.

**Call arguments are evaluated right to left, inline expressions included.** Writing the
offset math inside the call (`set_xyz_lazy_420600(x + sin*v, y + cos*v, z)`) gives the original's
y-first order and early load of z. A separate `PolarToCartesian` statement into locals computes x
first (`Char::UpdateFleeOrRunning_5504F0`).

**Ctor EH frame missing when the member ctors come first in the TU.** If the member
constructors are defined earlier in the same .cpp, VC6 infers they can't throw and drops the
ctor's EH frame. Moving the ctor above them restored it (`Hud::ctor_5D6CD0`).

**`A && (B || C || D) ? x : y` gets normalised.** Only a nested `if` with `y` repeated in the
outer `else` (VC6 tail-merges the copies) gave the original block order (`Ped::ReactToAttacker_465B20`).

**Ternaries into one local stored after a switch.** One store after the switch instead of one per
case, with `b ? 4 : 3` as setne/add and `b ? 1 : 2` as neg/sbb/add (`Char::SnapRotationToFace_54C090`).

**A switch default that sets a value then shares a fix-up.** `default: v = 127;` plus one fix-up
after the switch lets VC6 jump-thread the default (`ChooseRadioEmitterForVehicle_57E6C0`, closer).

**Fix16 constant parameter by `const Fix16&` in an inline helper.** A per-TU `Fix16(1)` passed by
value reorders the loads; a const reference matches (`Player::RestoreCarsFromSave_56A0F0`).

**Indexed store vs pointer local in a loop.** `arr[idx++] = v` puts the strength-reduced `lea`
in the preheader, after the loop entry check; an explicit pointer local is initialised before the
check (`CarPhysics::StepMovementAndCollisions_55E470`).

**Fix16 compares can push a small function over the inline budget.** In `sub_4F76A0` the
`Fix16_Point()` ctor went out of line until the compares were written on the raw `mValue`.

**Ctor defined earlier in the TU drops the EH frame around `new`.** Same cause as the Hud ctor
above: with the member/callee ctor body visible earlier, VC6 knows it can't throw. Put the
definitions in original address order (`SpriteTree::ctor_5C5E70`).

**A small constant `memset` looks like field stores.** A separate `xor`'d zero register storing
three dwords and a word was an inline `memset` of 14 bytes (`InitializeGame_4DA4D0`).

**A shift-down loop can be `rep movsl`.** `for (; i < N; i++, p++) *p = p[1];` becomes `rep movsl`
with no `movsb` for a variable `N`, or an unrolled load-load-store-store through a copied pointer
(`mov %esi,%eax` before the stores) for `N = 2`. A `memcpy` adds the `movsb`
(`Player::RemoveCarFromHistory_564680`, `AddCarToHistory_5645B0`).

**An inline bool helper as a condition can change block layout** where the expanded `&&` test
doesn't (`Car::IsSwatVanOrBankVan_403BC0` in `PedGroup::CoordinateGroupCarEntry_4C9F00`).

**u8 shift-or: `a <<= 4; a |= b; return a;`** gives byte ops (`shl %al`, `or %cl,%al`);
`return (a << 4) | b` promotes to int ops (`Frontend::GetNextUnlockedBonusStage_4B7360`).

**`Fix16::operator=` on a member is a scheduling barrier** and blocks constant CSE across it
(`UpdateCarRadioAudio_57E220`, 6 -> 1 diff lines). With `field_28_distance = 0;` VC6 can't hoist
the following `mov ecx, esi` or a constant load above the neighbouring stores; `.mValue = 0` or
`= Fix16(0, 0)` removes the barrier. `operator=` on a dead local is not a barrier. By-value Fix16 returns assigned through
`operator=` on a named local give the ecx return slot + `mov eax,ecx` (`TrafficSpawner::GetRandomTrafficSpeed_583750`).

**Pick the GetLength variant from the call targets.** Resolve the calls in the og csv: one
variant has out-of-line Negate/Abs/Multiply for x*x and inline y*y (`CarPhysics::ScarePedsOnDrivingFast_559C30`).

**`A + B` in one return expression evaluates the right operand first** for a member
`operator+`, which can be the original order (`CarPhysics::ComputeCombinedCenterOfMass_559EC0`,
which also needed `Fix16 m; m = f();` to copy the return into a register).

**An EH state above 0 at entry means extra named locals with constructors.** In `pistol_5DD860`
the frame size and entry state showed two `Fix16_Point` locals where we had one (0.721 -> 0.931).

**An if/else-if chain with nested returns, not a switch returning a compare.** `if (a3 == 1) { if (a2 == N) return 1; } else if ...` with one shared `return 0`, in the original test order (`BonusTracker::IsDeathCauseInGroup_432170`).

**Write `base + k*i`, not a running local.** VC6's strength reduction of `ypos + 40*i` gives the
original's induction variables and slots; hand-written running sums don't (`DrawScoreTable_4B5430`).

**`and al,0xFE` comes from `&= ~1u` on a 32-bit field.** `x & 0xFE` also clears the upper bytes
(`CanStepForwardWithRegionCheck_54ECB0`, also a bug fix).

**A dead `cmp $6; mov 0x6C(...)` with no test after it** is a condition folded into a default with
the same result (`Bink::OpenSlot2_5133E0`, `OpenSlot1_513560`). IDA cuts such functions off after the
`FatalError` call when the error path is the else branch laid out last.

**A store repeated in each branch vs once after the if/else.** Writing `field_C = 0` in both
branches changed which register holds zero and gave per-exit stores like the original
(`Object::ReleaseSubObjects_527F10`). Assigning `field_A4_display_time` in both branches kept 0
in `ebx` for three stores (`Hud_TextEntry::FormatAndSetupText_5D1B10`). The number and placement of
stores is worth trying whenever only a zero or constant register is off.

**Ang16 Normalize inlined on a register turns into a closed form.** With an `Ang16(s16, u8)`
by-value ctor VC6 replaces the Normalize loops with `(1439 - v) / 1440 * 1440`; the const-ref
`Fix16_To_Ang16_40F540` ctor left Normalize out of line (`CarPhysics::ApplyMovementStep_560F20`).

**A car_info flag method instead of `(flags & N) == N` inline** removed a `sete` in a `!a && !b`
chain (`PickUpCar_47F930`, closer).

**A parameter slot reused for a local means a logic bug can be hiding.** In
`Car::UpdateTrainCarriagesOnTrack_4413B0` the original reused a param slot and reloaded registers
from the out-params at the end of the loop: each carriage starts where the previous one was placed
(params copied into x/y/z locals before the loop, updated each pass).

**Zero-initialised byte locals and declaration order.** A byte local declared right after one VC6
keeps in a zero register is initialised from that register; earlier-declared ones get `movb $0`
(`Ped::AttackTargetStateMachine_46D460`, closer).

**10.5 can call the real function where 9.6f inlined a copy** (`GetSpeedVector_52ADF0`, not 9.6f's
482BA0, in `Object_3C::GetMovementSpeedAndAngle_521FD0`).

**A default that sets a value plus one check after the switch** (`if (cur == 1) {...; return;}`) lets
jump threading produce the original's `cmp $1; je` (`ExplosionPool::FreeLowestPriority_543690`, 113 -> 12).

**By-value returns: stack slot or eax.** If the original reads a by-value (hidden pointer) return
back from its stack slot, use a named local in its own block; it gets built in a dead parameter slot
(`Object::NewObj3C_528130`). If it reads it through eax, write `T x; x = call();` or pass the
temporary to an inline taking `const T&`; a `const T&` local doesn't work (`HandleWorldCollision_55FD00`).

**`Fix16::Abs` and `operator*` have the same inline size (57), so a GetLength budget cut-off that rejects both Abs
but inlines the first multiply can't come from the plain inline**: `ApplyImpactForcesAndDamage_55FA60` calls
`Abs_436A50` twice and inlines `x * x` (nested budget 61). A file-local copy with explicit `Abs_436A50` calls and the
natural `x * x + y * y` / `SquareRoot` gives it (`CarPhysics.cpp`, `GetLength_AbsOutOfLine_41E260`).

**An inlined helper's `u8` return read back and widened.** `movb $N,0x14(%esp); jmp join` per return plus
`mov 0x14(%esp),%eax; and $0xFF,%eax; cmp $5,%eax` at the join means the result went into an `s32` local
(`s32 v28 = inline_returning_u8(...)`): the byte temp is re-read and zero-extended, and the stores to the `s32`
field need no `and` (`ProcessGroundCollisionAndSurfaceType_55B970`). With a `u8` local VC6 compares `al`
directly and keeps `mov $7,%al; mov %al,mem`.

**A `this` loaded early into a callee-saved register before an inlined call's arguments** (`mov gMap,%edi; ...;
mov %edi,%ecx; call get_block`) means the inlined helper is a method of that object, not a static taking the
global inside (`Map_0x370::GetBlockSurfaceType_49EBE0`, 9.6f calls it with gMap in ecx).

**Where an unused `Fix16_Point` (EH state only) is declared moves the `xor` of the zero register.** Declared after
the first pointer load, the `xor %edi,%edi` that feeds the EH state init and a `= 0` local stays after the loads;
declared first or after the stores it is scheduled right after `push %edi` (`55B970`, found by the permuter).

**Some TUs inline GetLength with their own zero constant** and their own mix of out-of-line
Negate/Abs/Multiply/Add; give them file-local helpers (`Object::SetMovementVector_5224E0`, 528130).

**Jump tables need the explicit cases plus a separate default.** `case 4: default:` merged gives a
dec chain (`Char::TurnToFreeAdjacentFace_54C3E0`). Paths that all jump to one shared `xor al; ret` are a `break` out of
the switch to a `return 0` after it (`Object::ShouldCollideWithSprite_525370`).

**An inline helper whose operators stay out of line can't be called as is.** Our build would call
its own local copy of the operator, not the original's `Negate_4086A0`; use a copy of the helper with
the explicit `..._4086A0` call (`Sprite::RotatedRectCollisionSAT_5A0380`). Explicit calls to
declared-only `EXPORT` functions add an EH frame while an object with a destructor is alive; `throw()`
on those declarations removes it (`CarPhysics::UpdateReferencePoint_563460`).

**Calling a small inline helper costs an inline expansion.** Writing out `GetHalfExtents_4BA0A0`'s two
divisions kept both inline (`Sprite::FindOverlappingBoundingBoxCorners_5A0150`). A Fix16 multiply is
`imul` when it is the only inline one, `__allmul` when several share a sign-extended operand.

**Byte bit read: `((u8)field & 1) == 1`** gives `mov %cl; and $1,%cl; cmp $1,%cl`
(`Ped_List::FindClosestPedInViewCone_4713C0`).

**Callee-saved pushes in the middle of a function.** VC6 sinks `push ebx/edi` to the path that
uses them only when the other path returns from the switch: a switch whose default returns, with the
rest after the switch, replaced a goto into a case (`CarPhysics::ComputeSlopeCorrection_55AB50`).

**Merged case labels and jump tables.** `case 2` plus `case 3: case 4: case 5:` gave a compare chain;
giving `case 3` its own copy of the body produced the 2..5 jump table, and VC6 still merged the identical
blocks (`Object::UpdateMovementAndEffects_527070`). Writing each case separately also keeps a
constant in a register: VC6 counts constant uses before merging (`ExplosionPool::FreeLowestPriority_543690`).

**Take an inline's `this` into a local before the call** to set the prologue load order and the
register for a constant (`ExplodingScore::DrawNumbers_596C90`, with a private out-of-line copy of
the 9.6f inline 4B90E0).

**Implicit `u8 -> Fix16` arguments call the ctor out of line** (`FromInt_45C4E0`); `(s32)u8` builds it
in place inline; an explicit `Fix16(u8)` pushes the value (`TryCreateRoadblockAt_577370`).

**`Fix16(x + 1)` per iteration** is strength-reduced to an induction variable initialised after the
loop guard (`RectHitsDiagonalWall_4E11E0`, 175 -> ~12).

**One call after the switch, not one per case.** VC6 duplicates the call + ret tail back into each
case itself (`Ped::SetObjective_463570`, with a u8 mode local) or tail-merges the calls
(`Ped::SpawnWeaponOnDeath_45E080`). In 45E080 reading `field_1AC_cam.x/y/z` directly instead of the
by-value getters gave the per-case register rotation.

**EH state stores around temporaries depend on how the callee is defined.** A by-value class temporary
used as `this` for an out-of-line call gets no EH state when the callee is an inline function VC6
didn't inline (body visible), and keeps one when the callee is a plain extern declaration. So
`Fix16_Point::operator-` now has an inline body (its out-of-line copy is `MATCH_FUNC Sub_40AC80`, like
`operator+`/`Add_40AC50`). That matched `HandleCarCollision_55FF20`, `HandleObjectCollision_5606C0` and
`ComputeRelativePointVelocity_561130`; the callers that do keep the state call `Sub_40AC80` by name
(`Crane::HookPickupCar_47EF80`, `ComputeHookPolar_47F6C0`, `Trailer::UpdateTrailerAlignment_407CE0`,
`Weapon` `DrawElectricArc_5DE910`). `Object::ResolveCollisionWithPed_5229B0` is the same case. For a callee
whose own match needs it extern, add a `throw()` inline alias instead: `DivideInl_442CB0`,
`DivideInl_55F9E0`, `MultiplyInl_438FE0` and `AddInl_40AC50` call the same code without the state
(`Car::TryHitchTrailer_442810`). Putting `throw()` on the export itself moves code in other TUs.
Why this works: VC6 treats a function as nothrow when its (non-inline) definition was compiled
earlier in the same TU and can't throw. In a test file, `P P::Div(int)` defined above its caller gave
no state around `a.Neg().Div(3)`, the same body defined below the caller kept the state stores. So
where the original has no state around an out-of-line call, its TU probably compiled the callee first
(for 0x442CB0, `ProcessPedImpact_560B40` and `HandleObjectCollision_5606C0` lose the state; moving the
definition above them works too, but the `DivideInl_442CB0` alias is the convention).

In `DrawElectricArc_5DE910`, `(Fix16(a) -= Fix16(b))` evaluates `b` first, where `Fix16(a) - Fix16(b)` doesn't, and
an unnamed temporary instead of a named local kept the original's stack slots.

**A pointer local can be rematerialised while a repeated expression is CSE'd into a slot.** In
`Ped::FollowCarOnFootWithOffset_46A350` a `Sprite*` local was recomputed from `field_150->field_50`
each use; writing the expression out each time gave the original's stack slot.

**A one-case switch gives `dec; je`** where an `if` gives `sbb` (`ExplodingScore::DrawSingleNumber_597100`).

**A trivial inline getter instead of a direct field read changes load order**: with the getter the
global was loaded before the pointer chain (`Weapon::car_mine_5E2550`, `GetHeight_447E10`).

**Calling a non-`throw()` function while a `Fix16_Point` is alive creates the EH frame.** The original
`ComputeRelativePointVelocity_561130` has none. It matched with the inline-bodied `operator-` above;
marking the export `throw()` instead broke 5 matches.

**A block scope around a written-out rotation** (`{ Fix16 sin, cos, x_old; ... }`) lets the sin/cos
temporaries share stack slots with the argument temporaries (`EmitElectricArcParticle_540320`, 202 -> 21).
In a big function, writing the rotation in its own block with a local `Ang16 r(a - b); r.Normalize_406C20();`
instead of `RotateByAngle(a - b)` fixed the stack slots (the original reuses dead parameter slots) and gave
the out-of-line Normalize (`CarPhysics::HandleMapBoundaryCollisionY_55C5C0`/`X_55C820`).

A local declared at function scope can free a dead parameter slot for a temporary: with `Fix16 len` declared
in the block next to the `/ 2` call, the length took the dead `box_idx` slot and the `2` temporary got a frame
slot; declared at the top (assigned later), both share the parameter slot as in the original
(`CarPhysics::SpawnSkidSegment_55D200`).

**A 4-byte gap in a frame can be a `MAX_PATH` buffer.** `char path[256]` left `Start_NetworkGame_5E5A30`
4 bytes short in front of the next local; `path[MAX_PATH]` (260) matched.

**Declared, then assigned locals copy one by one.** `Fix16 left = rect.field_0_left; ...` for four fields
interleaves the copies through two registers; declaring the four first and assigning them (through the
getters 9.6f calls) gives the original's `eax`-only load/store pairs (`SpriteShape::UpdateRotatedBoundingBox_5A3550`).

**`Fix16(rng(3) - 1)` in the Particle_4C jitter** is `movswl; add $0x3FFFF; shl $0xE` in all five
originals. Initialising, `FromInt` or an inline helper give `shl; sub $0x4000`. The `add` form comes
only from assigning (not initialising) `Fix16(rng(n) - k)` into an uninitialised `Fix16` local and
then dividing it (`Particle_4C` 539480, 539040, 538060, 5384C0, 539890).

**Local declaration order decides how VC6 regroups a `Fix16` sum.** In `a + b + c` the operand order
doesn't matter; with the jitter/offset locals declared first (assigned later) VC6 adds
`field_14 + off_x + jitter_x` like the original (`UpdateDirectedProjectile_state_3_12_5384C0`).

**Implicit `s32 -> Fix16` by-value argument is built in the argument slot** (`push ecx; mov esp,eax;
shl; mov ecx,(eax)`); an explicit `Fix16(z)` is computed before the pushes
(`Car::TrySnapCarToNearestDrivableRoadAndDriveForward_445EC0`).

**`IsFlagSet_411930(N)` vs `field & N`.** The helper gives `mov/shr/test $1`; the direct test gives the
original's `testb` (`ApplyImpactForcesAndDamage_55FA60`, 205 -> 19).

**Load widths and bit tests, by source form** (probes, Oct 7; `S* s` with a `u16 f` at 0x78, `u32 a`):

| Source | Code |
|--------|------|
| `s->f & 0x200 \|\| s->f & 0x400` | `mov 0x78(%eax),%ax; test $6,%ah`: the two tests are merged on the loaded word (`Car::IsImmuneToExplosionType_43B850`) |
| `(s->f & 0x600) != 0` as a value | `mov ax; and $0x600; neg; sbb; neg` |
| `(s->f & 0x200) != 0` as a value | `mov ax; shr $9; and $1` |
| `if (s->f & 0xff00)` | `testb $-1,0x79(%eax)`, a memory test on the byte |
| `if (s->i & 0x100)` | `mov 0x7C(%eax),%ecx; test $1,%ch`, no memory test |
| `if (s->i & 0x80000000)` | `testl $0x80000000,0x7C(%eax)` |
| `if (a & 0x80) gb = 1; else gb = 0;` | `mov a,%eax; shr $7,%al` (`SetAltKeyState_498CB0`) |
| `gb = (a & 0x80) != 0;` or `gb = (u8)((a >> 7) & 1);` | `shr $7,%eax; and $1,%al` |
| `u8` -> `int` | `xor %eax,%eax; mov (..),%al`, never `movzx` |
| `u16` -> `int` | `xor %eax,%eax; mov (..),%ax` |
| `s8`/`s16` -> `int` | `movsx` |
| `u8` -> `u16`/`s16` | `movzx` to a 16-bit register (`movzbw`); the only `movzx` form in the original (18 functions) |

**A decrement in each branch, not once after.** Writing `--timer` in both branches gave the shared
`decb mem` tail and all pushes at entry; once after the if/else gave `mov/dec/mov` and late pushes
(`Train::UpdatePassengerAI_578390`, also a logic fix: an inverted `field_1818` test).

**Parameter slots reused as locals.** When the original keeps grid indices or loop counters in a
parameter's stack slot, VC6 packs extra locals into dead parameter slots. New locals declared in the
right order beat assigning to the parameters (`PathFinder::ComputePath_554AB0`: 216 -> 48 assigning to
params, then down to 12 with new locals, including a `new_z` local for a lazy `cur_z` store). Declaration order
decides which local gets the slot: in `RollingDigitCounter::DrawDigitsLeftAligned_492430`, `bFirst` declared first let `height`
take the dead `base_xpos` slot. The same function re-reads `field_9_str[idx]` at each test instead of
caching it in a `char` local, which keeps the original's re-test where VC6 would thread the jump.

**A zero-initialised local declared at the top becomes a zero register.** In
`PoliceCrew::State6_ShutDown_574720`, `u8 i = 0;` at the top made VC6 keep 0 in `ebp` for every null test,
zero store and `push 0` in the function. Declaring it just before its loop removed the zero register (410->119).

**`Fix16(s32)` and `Fix16(u32)` are separate out-of-line copies.** 0x4369F0 and 0x4926F0 have identical code but
are distinct COMDATs; passing a u32 where the original calls 0x4926F0 matched `Hud_PauseScreen::DrawPause_5D63B0`.

**A switch split on an odd value was two switches.** VC6 splits a sparse switch on the median case. When the
original splits elsewhere (110 in `sound_obj::SelectObjectImpactSound_413120`), write `if (x <= 110) { switch } else
{ switch }`.

**Switch lowering thresholds (measured, Oct 7).** From about 300 probe switches (`/O2`; the thresholds sit in a
table at `0x107A3288` in C2, row `[4, 4, 3, 255]`, decision code around `0x1074F318`). n = the number of case
labels (stacked labels and labels sharing a body count separately), R = max - min + 1:

- n <= 3: a `sub`/`dec`; `je` chain, no table. n >= 4: a jump table (`cmp`, `ja default`, `jmp [table+reg*4]`).
- A **byte index table** (`mov al, [bytes+reg]; jmp [table+eax*4]`) instead of a direct one when `3R >= 4n + 13`,
  i.e. when it saves more than about 8 bytes (direct 4R bytes vs R + 4(n+1) + code). The number of distinct targets
  doesn't matter. So 4 labels go to a byte table at R >= 10, 8 at R >= 15, 12 at R >= 21. Adding or dropping one
  empty case label, or widening the range by one outlier, flips this (`FatalDXError_4A3CF0`, `ExplosionPool`).
- A switch is **split** (recursively; pieces under 4 labels become chains) only when R > 255 **and**
  4n < R. Below a range of 256 even 6 labels over 255 values stay one byte table; 150 labels over 300 values stay one
  table too.
- **Where it splits** (about 150 more probes, Oct 7). Each split is `cmp x, P; jg <upper part>; je <case P>`, so the
  pivot P is the first case of the upper part. Usually P is the median case (index n/2 of the sorted labels). The
  exception is a dense run at the **low** end: if the lowest cases form a run of at least 5 labels with small gaps,
  P is the first case after that run, so the run becomes a table of its own, whatever the median is. A dense run in
  the middle or at the top doesn't move the pivot.

  | Lowest cases (then far-apart ones) | Pivot |
  |---|---|
  | `0..4` (5 consecutive) | first case after them |
  | `0..3` (4 consecutive) | median |
  | `0, 2, 4, 6, 8` and `0, 2, 4, 6, 9` | first case after them |
  | `0, 2, 4, 6, 11` | median |
  | `0..n-2` then `n+1` (last gap 3) | first case after them |
  | `0..n-2` then `n+2` (last gap 4) | the case `n+2`: the run stops before it |
  | `0, 2, 4, ..., 18` (step 2, 10 cases) | first case after them |
  | `0, 3, 6, ..., 27` (step 3) | median |

  A larger gap ends the run, but there's no simple rule yet: a final gap of 3 joins the run, while a whole run
  with step 3 doesn't count as dense. The code is around `0x1074D6B0`/`0x1074F151` and wasn't read.


**Identical bodies in an else-if chain are tail-merged** with a `jmp` into the first copy
(`CarAI::ManageCollisions_452A20`). Stacked case labels give a `cmp/jl/jle` range test, while separate
identical case bodies give the `sub/dec/je` chain (`Char::UpdateStandingStill_551CB0`).

**Moving a callee to its own TU brings back EH state stores.** With `GetBoundingBoxCorner_562450` defined earlier
in sprite.cpp, VC6 knew it couldn't throw and dropped the state stores around its calls in
`Sprite::FindCollisionIntersectionPoint_5A2710`. Defining it in CarPhysics.cpp (its address range) restored them
and gave the match. Worth checking in any WIP whose EH state stores are missing.

**EH state at entry counts the destructible locals declared up front.** When the original sets the trylevel to N
on entry, declare N+1 `Fix16_Point` (or other destructible) locals at the top, even one that stays unused, and copy
call results into them (`TryHitchTrailer_442810`, `ProcessPedImpact_560B40`, `SpawnSkidSegment_55D200`).
An unused `Fix16_Point` local also gives the EH frame (state 0) the original builds around an implicit
`Fix16(2)` argument (`Car::EmitExplosion_43D690`).

**`__forceinline` on pool constructors.** In `PedManager::PedManager` (0x470650) VC6 stopped inlining the pool
constructors once out-of-line Fix16 conversions appeared in the function; `__forceinline` on them restored the match.

**A by-reference argument stops tail merging of inlined calls.** In `Ped::FollowTargetStateMachine_46AC20` two
inlined velocity regulators with different arguments were merged into one tail by VC6; passing the argument by
reference (`RegulateVelocityByRef_433970`) kept them separate like the original.

**A dead store VC6 drops late keeps two tails apart.** The tail merge compares the instruction streams
after register allocation; a store to a memory local that only a later, folded compare reads is still there
then and is removed afterwards, so the two blocks differ when they are compared. `Frontend::DrawBackground_4B6E10`:
the second `GetTgaIdxsForMenuScreen_4B6B00` out param is a dword local (passed as `(BYTE*)&ret`, read as
`(u8)ret`) that also takes the last right-hand blit's result, followed by `if (ret == -10) { }`. Without the
store and the read VC6 merged the two retry blits into one tail (72 lines); with them the function matches and
no store is left in the code. 9.6f (VC7) keeps the store, which is how it was found. A register local
(`s32 r = blit(); if (r == -10) {}`) is folded before the merge and changes nothing; so does making one call's
result used (`return blit()`) and the other's not, which breaks the merge but costs a register for the value.

**VC6 keeps a dead loop-carried accumulator.** `x += len & ~1;` in a loop with `x` never read keeps both the
`and` and the `add` (and a pointer `p += len & ~1` likewise), where a plain dead `x = len & ~1`, declared in or
out of the loop, volatile or not, is removed (`LoadStringTbl_5121E0` experiments). A third live loop variable
also swaps which of ecx/edx the pointer and the running total get.

**Normalize out of line from the budget, not depth (corrected).** `ang + k` through `Ang16::operator+` inlines
operator+ -> ctor -> Normalize when the operator's nested budget allows it, and the Wolfy states that used hand
expansions (`AddNormalized`, explicit `Multiply_408680`/`Add_408660` rotations) now match in their 9.6f form:
`point.RotateByAngle_40F6B0(ang + kAng180_6FD3EE)` and `if (pNew) { ... }` with no early return
(`Explosion::EmitFireTrail_3_12_540D30`, `EmitFireTrail_4_540F90`, `EmitFireTrail_13_14_5411E0`). Three header facts made that work, see
"Inline sizes recovered from 9.6f and addresses" below.

**Inline sizes recovered from 9.6f and addresses.** The "top-level named calls" group (small functions whose
original keeps Fix16 operators out of line although a top-level budget can't run out) are hand-expanded inlines;
writing the 9.6f helper call needs the helpers' real front-end sizes and sites:
- `Sprite::get_x_y()` is an inline (9.6f 0x4207B0): its out-of-line copy 0x443580 sits in Car.cpp's address
  range, not sprite.cpp's. It returns a `Fix16_Point`, so it is charged (`CALL(udt)`) and counts as a site.
  Calls keep `get_x_y_443580` where two of its temporaries must not share a stack slot
  (`Crane::TargetTransporter_47F7F0`) or the extra site moves the original's cut-offs and nothing natural
  explains it yet (car_smg, oil_stain, fire_truck_flamethrower, TimerAfter50Handler, IntegrateMovementAndCollisions,
  GetHitchPoint, TryHitchTrailer).
- `Fix16_Point(const Fix16&, const Fix16&) : x(a1), y(a2) {}` is size 40 (free); the assigning body is 62 (charged),
  because each member's `Fix16()` default ctor is a nested site. The default `Fix16_Point()` stays 42 in every
  spelling while `Fix16` has a user default ctor (VC7 /Ob0 drops calls to empty ctors/dtors, so 9.6f can't tell).
- `Ang16::operator+`/`operator-` as in 9.6f 0x40E5A0/0x40E5D0: `s16 value = rValue + rhs.rValue; return
  Ang16(value, 0);`, size 54 (the one-line form is 56; state_4 needs the 2).
The free ctor shifted two hand-fitted matches; both came back with more natural source
(`CalculateRearWheelForce_5620D0`: the shared `brake_force3`/`field_A8` stores once after the if/else;
`ParticleManager::EmitWaterSplash_53F060`: `angle_1` declared at its first use).
Still open: `Crane::ComputeHookPos_47E620/47E730/ComputeHookOffset_47E840` (9.6f: SetXY, RotateByAngle,
get_x_y, +=) need nested budgets 223..264 and 208..222 for RotateByAngle, which no size/site combination found so
far gives both; `GetLength_41E260` with both Abs out of line but one multiply inline (equal sizes 57) is still
unexplained.

**A shared local in the first test makes VC6 skip the whole chain.** When one local feeds both the first type check
and a later chain of type checks, VC6 jumps past the entire chain when the first test fails. Reading the field
directly in the first check keeps the original jump target (`Car::CanCarCollideWithSprite_43AAF0`).

**`xor eax,eax; mov ax,..; mov al,..` is a 3-byte `memset(arr, 0, 3)`** (`GetMainAndBonusStagesFromSeqFile_4B4440`).

**Default-constructed `Fix16_Point` locals count against the inline budget** (`SpawnCabAndTrailerHelper_408370`).

**Block-scoped locals in different switch cases share a stack slot; function-scope ones get their own.** If the original gives each case's temporary a separate slot, move the declarations to the top of the function. Example: `WindowProc_5E4EE0`.

**Pass an inline's result straight into the call when the original does.** `mov (%eax),%edx; push %edx` right after the inline means `Call(..., *FindGroundZAboveCoord_4E4E50(&tmp, ...))`, not a local assigned first (`Ped::ExitCarStateMachine_46C250`).

**`speed * Ang16::sine_40F500(a)` vs `sine(a) * speed`.** With the by-value temporary on the right, VC6 loads both into registers (`mov table,%ecx; mov speed,%eax; imul %ecx`); the other order or `PolarToCartesian` gives `imull mem` (`Particle_4C::PoolUpdate_53D260`). The inline `Fix16 * Fix16` keeps its `imul` operand order whatever the source order, but indexing `gSin_table_667A80` directly instead of calling `sine_40F500` changes which operand goes in `eax` (`CarAI::ScanAheadForObstacles_452060`).

**Mixed inline/out-of-line operators inside one expression.** When the inline budget runs out mid-expression, some operands of a rotation or length stay inline (`x.Multiply_408680(cos) + y * sin`), so each site may need its own helper variant. The order of the out-of-line calls in the asm shows which operand stayed inline (`EmitFlameStreamSegment_53F4C0`, `SpawnDamageFireEffect_43B870`). Note: `compare_target_asm` can normalise an immediate `0` into a stable name, which makes its ratio unreliable (0x5D0850).

**Identical switch cases are cross-jumped only when their instructions are identical before scheduling.** `UpdateCircularBurst_state_5_539890` matches with cases 4 and 5 both written `set_id; dir.x = 0; dir.y = ...` (see "How VC6 copies and merges block tails").

**Out-of-line copies by address:** `Abs_436A50` is `Fix16::Abs`, `AssignNormalized_409300` is the `Ang16(const s16&, s32)` ctor (9.6f 0x401C60), `DivideInt_53E860` is `Fix16::operator/(const s32&)` (both COMDATs have an `inline_aliases.csv` row).

**Hoisting a rotation angle into a local changes evaluation order.** Storing the spread angle in the Ang16 local 9.6f uses gave the original's left-first `(A + ang) - B` (`EmitBloodBurst_53E450`, `EmitWaterSplash_53F060`).

**`if (c) goto ok; return;` gives an inline epilogue copy, `if (!c) return;` jumps to the shared one.** A return that is the fall-through statement after a conditional goto gets its own epilogue; use it when the original repeats `pop/ret` per check (`Garage::GaragesService_5349D0`, corner checks).

**Returns without RVO.** Where the original copies a call's result into the return slot (`mov (%eax),%eax; mov %eax,(%ecx)`) instead of building it in place, `return Fix16(x.mValue, 0);` or `Ang16 r = ...; return r;` reproduces it (`ComputeEngineTorque_561970`, `GetNextRotationToward_550F60`).

**`T x = f();` vs `T x; x = f();`.** Initialising constructs the result in the local's slot, so the value stays in memory; assigning goes through a temporary and lets it live in a register (`Type_1_6_InitCarEngineOrDamageSound_416260` speed, `Weapon::TraceBeamToHitTarget_5DE4F0` angle and steps).

**Use the labelled per-file asm for control flow.** Branch targets in `target_asm.json` are numeric offsets; `asm/<File>.cpp.asm` on the `claude/target-asm` branch has labels and is much easier for rebuilding loops and gotos (`read_input_device_498DA0`).

**Out-of-line Fix16 operators whose `this` is a copy point to a by-value inline helper.** If the out-of-line `Subtract_436A00`/`Add_408660` are called on a stack copy of the variable rather than the variable itself, the original passed it to an inline helper by value (`Fix16_Rect::ComputeShockPrism` in `ShockPedsAroundSprite_5DF270`).

**Constant registers in big functions** (ebp = 0 from a pointer local initialised to 0, ebx = 2, edi = 0xF) are often all that is left; they come from the original holding a local or constant across a region (`Ped::Threat_Reaction_AI_465270`, `Particle_4C::PoolUpdate_53D260`). No source form found yet.

**Out-of-line helpers can be mixed within one family.** `Is{North,East}BlockRoadType` call `GetBlockOrNull_452980` while `Is{South,West}BlockRoadType` inline `get_block_42A850` (`PublicTransport::BusesService_579CA0`). Check each call target separately.

**Reading a pointer through a different expression forces a reload.** `field_C_carriages[0]->field_54_driver` instead of a local `pBusCar->field_54_driver` stops VC6 reusing the loaded field (579CA0).

**Values held in registers going into a shared tail were computed per case.** When each case ends with `add %edi,%edx; jmp tail`, do the computation inside each case (`Ped::CalcApproachPointNearTargetPed_4645B0`). Same for cases that each divide and then share one multiply: `ratio = v / max; break;` per case into a function-scope local, one multiply after the switch. VC6 tail-merges the divisions and gives `mov eax,ecx; mov global,eax; imul ecx` instead of `imull mem` (`sound_obj::GetCollisionVolume_413A10`).

**A value every case assigns: write it once after the switch.** VC6 copies it back into each case like the original; writing it per case changes the tail merges and the constant registers (`Frontend::UpdatePageFromUserInput_4AE2D0`). In the same function a constant-count zeroing loop gave the original's word/byte stores at fixed offsets where `memset` took the address into a register first (also `Frontend::ctor_4AF2A0`: constant-count loops
store off `esi` with their own `xor` zero register and no `lea`), and a separate `if (page == A || page == B || page == C)` after an else-if chain let VC6 thread the known value without a goto.

**A dominated repeated test folds to a jmp.** `if (t < 0) { ...; if (t < 0) goto X; }` loses the second test; `if (t < 0 && !c) return; if (t >= 0 && c) A else if (t >= 0) C else B` keeps the original's test on the fall-through edge (`Hud_Pager::DrawPager_5D2AB0`). VC6 also drops an
`if` that repeats an earlier identical compare but keeps it with the operands swapped: `-19 <= x` after
`x < -19` reproduced the original's redundant re-test (`Hud_GangRespectBars::DrawGangRespectBars_5CFA70`).

**Freeing inline budget brings inlines back.** Writing the out-of-line calls the original makes (`DivideAssign_539F90`, `Multiply_408680`) let the `Fix16_Point_POD` ctors inline again (`UpdateObjectBeamLink_state_38_538AC0`, `EmitImpactParticles_53FE40`).

**The EH entry state counts every object with a destructor or EH-tracked ctor, used or not.** When only the initial `mov [ebp-4], N` differs, add the missing object (an unused `Fix16_Point` local in `Weapon::car_smg_5E2940`). If that shifts registers, move declarations around: there `Ang16` first, the temporaries at function scope and an `Ang16` copy before the first call fixed them. The permuter found the order.

**Large functions can hit the VC6 inline budget.** When normally inlined ctors (`Ang16`, `Fix16_Point_POD`) or a small multiply show up as calls only in one big function, and moving code pushes *other* inlines out of line, the function is at the budget. Free budget by writing the helper body out by hand (`Ang16(...)` and `Normalize_406C20()` in a block scope, `y*y` written out) in `CarPhysics::CalculateRearWheelForce_5620D0` (0.715 to 0.976). See also 538AC0.

**Store and load order follows the source statement order** and inline getters, so try
reordering statements and using the existing inline accessors.

**`memcmp`/`operator==` operand order picks `esi`/`edi`.** For an inlined 16-byte compare
(`repe cmpsl`), the left operand goes in `esi` and the right in `edi`. Swap the sides
of `==` if they are the wrong way round (`NetPlay::InitializeConnection_51E5C0`).

**`a > b ? a : b` on `Fix16` goes through memory.** VC6 picks the address of the larger
operand (`lea ...; jg; lea ...; mov (%eax),%edx`). `Fix16::Max` and `MaxAbsDistance_42A6B0`
do the same. Keep it in registers with `if (!(dx > dy)) { dx = dy; }`, which gives the
original's `cmp %eax,%edx; jg; mov %eax,%edx` (`Police::UpdatePursuitTargets_56FBD0`, 0.924 -> match).

**A value picked by an `if`/`else` chain vs a ternary chain moves a later sum to another
register.** In `sound_obj::HandlePedVoiceEvent_423080`,
`else { vol = voice == 4 ? 35 : bTank ? 62 : 40; }` instead of two more `else if`s fixed which
register the following `rate + RandomDisplacement(...)` used. The permuter found it.

**One expression can forward a field across a call.**
`field_20 = Get(samp) + Disp(field_14_samp_idx)`, right after `field_14_samp_idx = samp`,
pushes `samp`'s register for `Disp`. Split into
`s32 rate = Get(samp); field_20 = rate + Disp(field_14_samp_idx);` and `field_14` is
reloaded after the call, as in the original (`sound_obj::HandlePedVoiceEvent_423080`). Splitting
can also spoil the register allocation: in `ProcessEffectOnlyObject_41E850` it gives the reload but
swaps registers (score 40 -> 74).

**Put the zero-initialised accumulator first.** `xor %ebp,%ebp` before two `mov %bl,mem`
stores means the `s32` was declared before the two `u8 = 0`s
(`sound_obj::PoliceRadioMessageGeneration_426790`).

**Field-index locals: try every declaration order.** Four `u16` locals loaded from the same
struct (the junction link indices) gave 0.930, 0.585 or a match depending only on their
declaration order (`RouteFinder::InitSearchWithDirection_5895C0` needed north, south, east, west; its sibling
`ExpandNodeUnlessOffScreen_589BB0` needed north, south, west, east). With 4 locals it's 24 builds, so script it.
The same function also needed `RouteSearchNode* pStart = field_861C_nodes;` (used for the memset,
`field_A82C_open_list` and the `field_4` store) for VC6 to reuse the `lea` register, and the
"primary direction" test written as `if (!x) { fallbacks } else { primary }`.

**The order of local saves decides register rotation later on.** When a function saves
some fields to locals before calls, the statement order of those saves can leave the load
schedule the same and still rotate the registers for the rest of the function. Try every
order (`PedGroup::PromoteMemberToLeader_4C9680`: four saves, one order of 24 matched).

**A hidden return pointer means a by-value return.** A class with a constructor (`Fix16_Rect`,
`Ang16`, ...) is returned through a hidden pointer that the caller pushes after the other
arguments. The function then returns that pointer in `eax`, and the caller uses the slot it
passed. So a function that fills a pointer argument and returns it, with `ret $4` for one
"argument", is really `T Func()`. Declare it that way. Build the object in the `return`
statement (`return Fix16_Rect(...)`, adding an inline constructor if needed): VC6 has no
named return value optimisation, so `T t; ...; return t;` adds a copy
(`Car::GetOrientedHalfExtentsRect_441600` went from 0.712 with a named local to a match;
`Ang16::SubtractNormalized_409340` with `return Ang16(rValue - toSub.rValue, 0)`). On the caller's side
this also removes the need for a raw buffer to get around a zeroing default constructor
(`sound_obj::HandleTruckCorneringAudio_417FD0`).

**Nested member access instead of a local pointer.** `a2->field_0->field_8->Get()` written
out in full can schedule its loads differently from a `Car* pCar` local
(`sound_obj::HandleAICarEngineSound_418190`: the local loaded the car before a global,
unlike the original).

**Read-then-reset through an inline method.** `s32 d = t.b - t.a; t.init();` written out
lets VC6 hoist the next object's loads above the zero stores. The original had an inline
method (`s32 TakeElapsed() { s32 e = field_4 - field_0; init(); return e; }`), which keeps
each load pair before its own stores (`FrameProfiler::UpdateProfiling_4FFA90`, 0.667 to a match). The same
function also needed `wsprintfA` (an import, `calll *0x5FE1BC`) rather than `sprintf`.

**Getters vs direct field reads change register choice.** Reading `p->field_1AC_cam.x`
directly instead of through an inline `get_cam_x()` that returns `Fix16` by value can give
the same instructions with different registers (`this` in `edi` rather than `ebx` in
`PedGroup::UpdateMemberTightFollowState_4CA820`). Try both.

**Bitfield reads through an inline getter.** `if (!p->field_21C_bf.b2)` gives `test $4,%al`.
An inline that returns the bit (`u8 GetPanicking() { return field_21C_bf.b2; }`) gives
`mov %eax,%ecx; shr $2,%ecx; test $1,%cl` (`PedGroup::GroupAttackPed_4C9B60`).

**Operand order matters.** `a + b` vs `b + a` changes which value is loaded first and which
register holds the result (`ProjectOntoAxis_5A5AA0`). Writing `x |= f()` instead of
`return f() | x` keeps the result in the first value's register
(`CarPhysics::CheckAndHandleCarAndTrailerCollisions_55EB80`).

**Block-scoped locals share stack slots.** VC6 overlaps the stack slots of locals declared in
different blocks (for example different `case`s). If the original reuses one slot for
unrelated values, declare them inside their own blocks rather than at function scope. If
instead two identical blocks use the same slots, declare the locals once at function
scope (`NetPlay::OnPacketReceived_51F870` for the first, `NetPlay::NetworkTick_51ED00`
for the second).

**How VC6 orders stack slots.** Declaration order does not matter. Measured on small test
functions (`/O2`): locals are sorted by size, smallest at the lowest offset (a `short`
below an `int`, an `int` below an 8-byte struct, which is below a 12-byte one). Within one
size, the local with more references gets the lower offset, and each field access (`p.x`,
`p.y`) and each half of a struct copy counts as one reference. Ties go to the local that
is used first. References inside a loop don't get extra weight, at least not enough for
one in-loop use to beat two outside uses. So when two same-sized locals sit in each
other's slots, change how often each one is referenced, not where it is declared. When a
named local's slot is reused later for a temporary, the original declared it in an inner
block (see "Block-scoped locals share stack slots" above).
`Scripts/bin_comp/frame_slots.py` prints a function's asm with `esp` offsets rewritten as
fixed frame offsets (it tracks pushes and call cleanup), so the slots of the original and
of a build can be compared line by line.

**Declaration position moves a zero store.** A loop counter declared before an `if` gets its
`= 0` store scheduled before the test, not inside the block (`EmergencyCrew::CleanupExpiredEntities_5CC1C0`).

**A variable index blocks load hoisting.** VC6 moves a later load above a store with a
constant array index, but not above one through a variable. Inside `case 6:`, writing
`timers[power_up_idx] = 1200` instead of `timers[6] = 1200` keeps the following
`field_2C4_player_ped` load after the store (`Player::CollectPowerUp_564D60`).

**VC6 picks the call order in `a() + b()` itself.** Swapping the operands doesn't change it.
A temporary (`s32 r = b(); r += a();`) forces the order, but the result register can still
differ. See the include order note below too (`sound_obj::sub_412D40` and siblings).

**Include order can change codegen in a TU.** In sound_obj.cpp, the order VC6 emits two calls
in `a() + b()` depended on where `cSampleManager.hpp` was included, and the effect isn't
monotonic. If a function matches when compiled alone (copy it into a small .cpp under
`build_vc6/` and use `build.py --single_cpp ../build_vc6/x.cpp`) but not in its TU, try
moving includes and check `compare_builds.py` for regressions.

**An inline helper changes what else gets inlined.** If the original inlines the first
`Fix16` operator of a formula and calls the out-of-line copies (`Multiply_408680`,
`Add_408660`, ...) for the rest, while yours inlines all of them, the formula was probably
inside an inline helper in the original. Moving it into one (a `static inline` function
or a class inline) made VC6 stop inlining after the first operator in
`RouteFinder::ShowJunctionIds_588620`. The reverse also happens: adding an inline call
before a formula can push the formula's operators out of line (`Trailer::GetHitchPosition_407BD0`).

**Inline functions: often only the first call gets inlined.** When a function calls the same
inline function several times, VC6 often inlines the first call and emits real `call`s for
the rest. Since those calls need a body, an out-of-line copy of the "inline" function is
emitted too. That copy is a function in the original binary as well, often a small `Fix16`
helper with no obvious caller of its own. So a function whose first use of a helper is
expanded and the later ones are calls isn't necessarily written differently: it can be
the same inline method used several times. Before rewriting it by hand, try calling the
existing inline method (or making the helper `inline`). Note that the out-of-line copy
lives in whatever TU emits it, which is also why the duplicate helper copies mentioned
under "Duplicate helper copies" exist.

**Tail merging across `case`s.** Cross-jumping also merges identical case tails: a copy of the
word case's `if (error_ret >= 0) return k_gci_ok;` in the byte case becomes the original's
`push $1; jmp <other case's call>` (`ParseTokenAndPush_430C70`). It keeps one copy by its own
rule, so when the original jumps the other way round, end the case with a `goto` to a label in
front of the kept code (the boxes case in `sound_obj::SelectObjectImpactSound_413120`).

**A "point" local that lives half in a register.** If the original keeps one coordinate of a
constant pair in a register and the other in a stack slot, with no EH state for it, the pair
was two plain `Fix16` locals, not a `Fix16_Point` (which has a destructor and adds an EH state
and a slot). `Particle_4C::UpdateLargeBallisticDebris_state_35_53AE60` went from 0.839
(`Fix16_Point`) to 0.924 (`Fix16_Point_POD`) to a match (`Fix16 x, y`), keeping the zeroed
`Fix16_Point point2(0, 0)` that the original also constructs and never uses.

**Stack slot order isn't declaration order.** Two local arrays or a set of scalars can come out
in a different order from the original whatever order they're declared in.
**The rule is now known** (`Scripts/regalloc/README.md`, "Stack slots"; `slotlog.py` prints it per function):
slots are ordered by size, then by the number of memory references (more = lower), then by first reference, and a
local shares the first earlier slot whose scope it doesn't overlap if it is at most twice that slot's size. The
cases below all follow from it. If the
original's slots look like one block, try one array. In `FatalError_4A07C0`, six route
coordinates had to be one `s32[6]` with the second triple stored back to front.
The source order of stores can decide slots too: in `MapRenderer::set_shading_lev_4E9DB0` the order of
independent stores to `this` fields moved the slots of spilled byte locals, while their declaration
order didn't. Storing the fields in offset order matched. In `GetMainAndBonusStagesFromSeqFile_4B4440`
the slots of tied arrays follow the push order of their `StoreStrings` call; VC6 ignores the declaration
order of equal-size arrays, and one local struct whose field order sets the layout matched it. Declaration
order also didn't change the slots of equal-size `Fix16_Point` locals (`ComputePointVelocity_561380`) or
case locals (`Explosion::EmitBuildingDebris_22_23_24_25_542E30`).

**Copy through a local to get a spill.** `mov (%edx),%eax; mov %eax,X(%esp); fildl X(%esp)`
instead of `fildl (%edx)` comes from copying the value into a local object first
(`Fix16 value = *va_arg(va, Fix16*); value.AsFloat()`, `FatalError_4A07C0`).

**Failure path laid out before the success path.** If the original falls through into the
cleanup/failure block after a check and jumps forward to the success code, make the failure
code the body of `if (hr != DP_OK) { failed: ...; return 0; }` and have earlier checks
`goto failed;`. A success label at the end doesn't work: VC6 moves it back up
(`NetPlay::CreateModemAddress_51E2B0`).

**Placing a shared failure block right after a loop.** When the original's loop ends with
`je <loop top>` and falls straight into a `return 0` block that earlier checks also jump
to, with the success code after it, make the read call the condition of a `for`:
`for (len = N; !Receive(...); len = N) { if (ok) { ...; return 1; } ...; if (c) break; } return 0;`.
VC6 rotates it into the read before the loop and the one at the latch. A `failed:` label after
the success code, or a `goto success` from the loop, gets laid out the other way round
(`NetPlay::Receive_51F010`).

**Uninitialised locals are "loaded" from argument slots.** An uninitialised local can be
given a stack home that overlaps an argument, so its first use shows up as
`mov N(%esp),%reg` reading that argument. It isn't a real read of the parameter, so
leave the local uninitialised (`NetPlay::sub_521770`).

**A dword read at an odd offset.** `mov 1(%ecx),%ecx` followed by a shift by `cl` is a 32-bit
field at offset 1 of a packed message, not a byte (`Net_4DA9F0` reads the player index as
`*(s32*)((u8*)p + 1)`). Reading it as `p[1]` gives `xor; mov 1(%eax),%cl`. In the same
function, repeating the global (`*(u8*)gpInputBuffer_6F58C0`) instead of a `u8* pMsg` local
put the pointer and the value in the original's registers.

**Struct copies load through a pointer register.** `mov (%edx),%esi; mov (%esi),%ebp; ... mov 4(%esi),%esi`
into consecutive fields is a struct assignment (`entry.inputs = *pData->p`), not two
separate field copies (`NetPlay::Add_5216E0`).

**`memset` position moves register choice.** Where a `memset` of a local sits relative to
other stores decides which register holds the zero and which holds addresses. Try it
before and after the neighbouring field stores (`NetPlay::SendPing_51EF60`: the payload
`memset` goes after the header stores; `Send_521DB0`: the payload is filled in before the
header `memset`).

**A flag VC6 should have optimised away.** If the original zeroes a local, tests it once and
sets it, without VC6 folding any of that, the flag may be a `volatile` alias of a dead
parameter's slot: `volatile BOOL& bDone = *(volatile BOOL*)&lpData;` (`NetPlay::EnumAddress_cb_51E030`,
still WIP for other reasons). Might be worth trying on `RouteFinder::SearchToDest_589E20` below.

**VC6 drops tests it can prove.** If the original tests a flag at the top of a loop that is
known to be 0 on entry, VC6 won't reproduce it however you write the loop
(`RouteFinder::SearchToDest_589E20`, unsolved).

**Stack slot sharing needs block scopes.** If the target puts two short-lived locals in the same stack
slot, e.g. a `u8` index used once and a later `u32 len = sizeof(x)` read-size, and your frame is 4 bytes
bigger, wrap each one in its own `{ }` block. VC6 only overlaps slots for variables in disjoint scopes; the
original probably had them inside inline helpers. `Frontend::LoadMapFilenamesFromSvg_4B4EC0` went 0.867 → 1.0 from this alone.
A `static inline bool` helper does the same job and reads better: `CarAI::ReverseOrNeutral_453C00` matched once its
Ang16 angle test moved into one, so the test's temporaries got their own scope and a later speed temporary
reuses their slot.

**A local can live in a parameter's slot.** Once VC6 has a parameter in a register (here
`hInstance` in `esi`), it may put an address-taken local in that parameter's stack slot
(`lea 0x7C(%esp)` above the return address). If your frame is 4 bytes too small and one `&local`
points at the wrong slot, add the out-parameter local the original had instead of passing one
local twice, and try both declaration orders: one of them goes in the parameter slot
(`WinMain_5E53F0`: `GetDirectXVersion_4C4EC0(&dxVer, &osKind)` with `dxVer` declared first).

**Try the permuter's depth 2 before hand-editing.** Two changes that are each worse alone can match
together (`RouteFinder::NoRefs_589210`: a local's type and the order of two assignments). That's
`Scripts/permute.sh ... -m exhaustive -p <passes> --depth 2`; see docs/permuter.md.

**`T x; x = f();` vs `T x = f();` for a by-value return.** The assignment form returns into a
temporary and keeps the value in a register; the initialiser form has the call write straight into the
local's stack slot (`sound_obj::HandleTankMovementSound_414A50`, with a `Fix16`).

**A `volatile` local keeps a flag in its stack slot.** When the original stores a flag to the stack and
reads it back where VC6 would keep it in a register, `volatile bool found = 0;` reproduces that
(`Ped::ExitTrainStateMachine_46D240`, from upstream).

**A by-value max helper instead of `Fix16::Max`.** `Fix16::Max` reads through memory. A file-local
by-value `if (a > b) b = a; return b;` gives the original's register use and keeps the call nesting
(`CarPhysics::ComputeRequiredSweepSteps_55A6A0`).

**`new T()` without an EH state: declare T's constructor `throw()`.** When the original calls T's
constructor out of line with no EH state around `new`, `T() throw();` removes the frame. Write
`T* p = new T(); g = p; if (!p)`: assigning straight to the global let VC6 jump past the store
(`ScriptManager` ctor 0x512CE0 with `MissionCleanupList`).

**Operand order inside a shared inline helper matters, and 9.6f shows it.** `Ang16::PolarToCartesian_41FC20`
computing `sine(angle) * radius` (the 9.6f order) instead of `radius * sine(angle)` fixed
`Car::IsStoppedWithPavementAtDoor_43B140`. The helper has 76 call sites, so run `compare_builds` after such a change.

**A by-value class argument pushed as plain dwords, with an EH frame in the callee.** The caller pushes
the members directly, but the callee still destroys the parameter. That is a class with a destructor
and no user-defined copy constructor: `Fix16_Point`'s inline copy constructor builds the copy in place
instead. `Fix16_Point_ByValue` in `CarPhysics.hpp` is the parameter type of
`ApplyForceAndIntegrate_55F7A0`, which matched its caller `ApplyForceWithTrailerRedirect_55F740`.
A POD parameter matched the caller but lost the callee's EH frame.

**A result flag with one return after the loop.** `result = 0` at the top, `result = 1` on the
found path and one `return result` after the loop fixed every register in
`NetPlay::MovePlayerToGroup_520040`, where returning from inside the loop didn't.

**A by-value return from one local keeps one register across cases.** `Explosion::GetBlastRadius_541680` returns `Fix16`
through the hidden pointer. Assigning one local in each case and `break`ing to a single `return k` keeps
the same register in every case block; a `return` per case alternated `ecx`/`edx`. Leaving the local
unset in `default` reproduces the original reading the argument slot.

**`Fix16::Add_408660` is the out-of-line `operator+`.** `a + b` uses the inline operator; where the
original called the exported copy at 0x408660, write `a.Add_408660(b)`. It used to be a const `operator+`
overload reached through `(const Fix16&)` casts or `const Fix16` locals. `Garage::ValidateParkCommand_534650`
matched with the unused sum on a `const Fix16` in its own block, so a later `u8` temporary reuses its stack slot.

**`return T(tmp.field)` copies out of a by-value call's temporary.** The original copies from the temporary
atan2 returns into, straight into the hidden return slot; a named local copies from its own slot instead
(`Car::GetCornerAngle_4403A0`: `return Ang16(atan2(...).rValue);`).

**A temporary that only gets an `init` call is raw storage.** `GangPool::SwapGangSlots_4BF230` calls
only `Init_4BED70` on its swap temporary, with no Gang ctor or dtor: a `u8` buffer plus a reference to
it, with the init called explicitly.

**Explicit `Fix16(113)` vs an implicit `113` argument.** In a big function the explicit form is built out of
line into a reused stack temporary and copied; the implicit conversion is built straight in the argument slot.
One call can mix both (`Explosion::UpdateExplosion_18_19_20_32_33_542790`: explicit x and y, implicit z).

**Which value you pass can decide the whole function's registers.** Passing the stored field
(`pCar->field_68_scale`) instead of the parameter it was just set from fixed `CarManager::SpawnCarAt_446230`.
A trivial getter instead of a direct field read does the same (`GetCarInfoIdx_411940()` in
`sound_obj::HandleHeavyVehicleStopSound_417E30`).

**A private copy of an inline that calls the out-of-line Fix16 helpers.** When a function's Fix16 operators are
calls in the original but the shared inline expands them, a file-local copy of the inline written with
`Negate_4086A0`, `Multiply_408680`, `operator+` and `SquareRoot_436A70` matched `Car::ManageDrowning_43E560`.

**Original inline asm.** `sprite_delta::Delta_5ABA00` and `Delta_5ABA40` use `lodsw`/`rep movsb`/`loop`,
which VC6 never emits from C: they are `__asm` blocks.

**`<new>` pulled in through `sprite.hpp` can drop destructor EH frames.** `sprite.hpp` includes
`gbh_graphics.hpp`, which includes GTA2Hax's `DmaVideo.hpp`, which includes `<set>`/`<vector>` and so `<new>`
with its `throw()` `operator delete`. That is why `DoorPool::dtor_49D570` lacks the original's EH frame, and it
can affect destructors in every TU that includes `sprite.hpp`. Fixed in `gbh_graphics.hpp`: unless the TU
already has `<set>`/`<vector>`, their include guards are set and `DmaVideo.hpp`'s two `Renderer` members get
placeholder `std::vector`/`std::set` types (no game code uses `Renderer`). No matched function changed and the
destructor matched (3304 -> 3305); no other WIP score moved.

**Arguments are evaluated right to left, so the first one computed is the last parameter.** The diagonal
MapRenderer faces call `atan2_fixed_405320(dy, dx)`: `dx` is computed first. Getting the order wrong also
flips which angle range the face tests (`MapRenderer::sub_4EC450` and siblings).

**`Fix16(f32)` multiplies by `16384.0f`.** The original uses `fmuls` with a float constant; the constructor in
`fix16.hpp` now does too (no matched function changed).

### x87 code: the scheduler works in 81-node windows

Code generation fixes the x87 instruction order (the expression tree, Sethi-Ullman style). C2's Pentium
list scheduler (`0x1072a20f`) only moves integer instructions around it, per basic block, in windows of at
most 81 instruction nodes. A window ends at a label or branch, not at a call. Within a window the ready
instruction with the longest latency-weighted path to the window end goes first. Ties keep source order.
Two integer instructions can pair; an x87 instruction issues alone. Nothing moves across a window
boundary. So where the 81st node falls decides, for example, whether a dead `mov %ebx,hi` is hoisted to
the top of a block or waits for its `fiadd`.

Nodes that emit nothing still count. Each of these adds a no-op node:

- a parenthesised float subexpression: `((a*b))` adds two, and `ToFloat()`'s `(mValue / 16384.0f)` adds
  one for each call that isn't CSE'd;
- an `(f32)` cast of a float expression;
- a store to an `f32` local, even one that is optimised away.

A no-op node also delays the next x87 op by one cycle. That is the "rounding node" of `Set_UV_4F4190`
and `FrameProfiler::DrawProfileHistory_4FFD90`:

- `Set_UV_4F4190` only matched with `f32 u = uv.x.mValue; ... = u / 16384.0f;`. With `ToFloat()`,
  `fmuls` came before the index load `mov (%eax),%ecx`; the local put it after.
- An explicit `(f32)` cast of an int adds no node.
- Changing `ToFloat()` itself breaks `ProjectVertTop_4EAE00`/`Bottom_4EAEA0`, so the original used both
  forms.

Parentheses also block reassociation. VC7 ignores them, so the 9.6f check can't tell the paren forms
apart.

More observations (from `DrawText_5D8A10`, `Sprite::Draw_59EFF0`, `ProjectVert_4EB940`):

- **Node count is not "one per paren pair".** `Fix16 u(((w - 0.0001f)))` adds two nodes and matched
  `DrawText_5D8A10` (regsearch: limit 76, 4 nodes short); `(((( ... ))))` around the same argument adds
  three, `(f32)(x)` one and `(f32)((x))` two. Extra parentheses around a `ToFloat()` call result, or
  around one that is already parenthesised, often add nothing: in `Sprite::Draw_59EFF0` 1 to 4 extra
  pairs around the y line's `field_60.x.ToFloat()` all gave the same code. Count with `sched.sh` after
  each change instead of assuming.
- **Parentheses inside the `Fix16(f32)` constructor body add nothing** to the caller's window (the
  argument is stored to the parameter first, one node, and that is all the caller sees). Put them at
  the call site.
- **regsearch's diff ignores register names.** A limit that gives 0 there can still leave an `ecx`/`edx`
  swap. `DrawText_5D8A10` needed one more, non-x87 change: declaring `sprite_w`/`sprite_h` ahead of
  `cur_xpos` (function top, assigned in the loop) gives the original's `mov cur_xpos,%ecx;
  mov sprite_w,%edx` for `cur_xpos + sprite_w`. Declaration order is irrelevant for stack slots but
  does break register ties.
- **A window break can be right and an x87 op still issue too early.** The first instruction of a window
  issues as soon as it is ready; in the original, `Sprite::Draw_59EFF0`'s y-line `fmulp` at the start of
  a window waits two cycles behind two integer moves, ours issues at once, although every window break
  is where the original's is (regsearch finds no better limit). About 600 paren/helper variants of
  `ProjectWorldPointToScreen_4BA4D0` (greedy and all pairs) got to these 2 lines but not past them.
  `ProjectVert_4EB940` ends the same way (4 lines: one early `mov` at the window start, one epilogue
  `pop` placed before an `fmuls`).

When a function differs only in integer/x87 interleaving from some point of a long straight block,
count the nodes and search the window limit, then look for the missing parentheses or casts. The tools
are in `Scripts/x87_sched/`: `sched.sh` prints the windows and the schedule, and `regsearch.py` finds the
limit that matches. For a worked case, see the MapRenderer entry under "Still unexplained".

Other float shapes that change the code:

- **`fild x; flds c; fsub %st(1),%st` ... `fstp %st(0)`** (a converted int kept on the x87 stack and
  popped unused later) means the same float value appears twice in the tree and one use was folded by
  CSE. `FrameProfiler::DrawProfileHistory_4FFD90` matched with `left = 630.0f - fx; right = 630.0f - fx + 1.0f;`: the second
  `630 - fx` becomes the stored `left`, the kept `fx` is popped. `right = left + 1.0f` gives `fsubrs`.
- **A float conversion written out at each use is computed once.** `(a + b).ToFloat()` repeated per
  corner makes VC6 compute it once, keep it in a stack temp and copy it with integer moves, as the
  original does; a named `f32` local stays on the x87 stack (`DrawText_5D8A10`, 229 -> 20, now a MATCH;
  four `f32` locals for the corners also cost it stack slots, 226).
- Operand order of commutative `*` and `+` makes no difference (the compiler canonicalises it), and
  neither do (u32)/(unsigned)/`*(u32*)&` variants of the u32 -> float conversion. Compiler flags and
  builds (RTM to SP6) don't change the schedule either.

- **Moving one window break without moving the next ones.** When `regsearch.py` (or a manual `LIM` run)
  finds that two adjacent windows need limits like `76,84` (one break 4 nodes earlier, the next one where it
  is), add 4 no-op nodes before the first break and remove 4 between the two breaks, in a per-call-site
  copy of the inline helper. To find which conversions sit before which break, compile each single change
  with `sched.sh -l` and align the window op lists against the base (difflib on the op codes): that gives
  each change's node delta before every break, and the combinations can be picked arithmetically instead
  of scored blindly (`Sprite::Draw_59EFF0`: an `ProjectWorldPointToScreen_First_4BA4D0` copy for the first
  of four expansions, 2 lines -> MATCH).

A quick way to test such variants: `Scripts/tu_harness/tu.sh` compiles a preprocessed copy of the TU
(about 3 seconds) and diffs single functions, `score.py` scores a whole TU. Status and next steps for the
MapRenderer cluster, and how to check helpers against 9.6f with VC7: `docs/x87_handoff.md`.

### Integer scheduling: what the IL order decides

`sched.sh -r` (Scripts/x87_sched) prints the ready list and priorities for integer-only functions too, and most
"two independent instructions swapped" near misses are a tie on priority decided by IL order:

- **Loop counter init vs a store before the loop.** The loop optimiser appends its preheader code (the count-down
  counter init, strength-reduced pointer inits) at the *end* of the preheader block, after every statement written
  before the loop; a hoisted invariant store lands before them too. Both a constant store and `mov $3,%ebp` have
  priority 4.0, so the store always issues first. The original of `PlyDat::SavePlySlotDat_56BA60`
  has the counter init first because `len` is an induction variable (`len++ / len += 4` in the loop body, as the
  matched `SaveHiScores_56BF20` writes it): VC6 folds its final value (126) into one store that it emits with the
  loop optimiser's code, after the counter init. A plain `len = 126` anywhere never gets there.
- **A `volatile` store is a barrier for the compare after it.** The scheduler log shows the volatile store with a
  latency-0 edge to the following `cmp`, so `cmp $0xF,%al` can't move above `mov %edx,4(%esp)` in
  `sound_obj::ProcessPoliceRadioWordsPlayback_427220`; the original has the compare first, so its dead local
  isn't volatile, and nothing found so far (address taken, struct/union/array local, `memcpy`, inline taking a
  reference, pointer store) keeps a non-volatile dead store alive through VC6's DSE. Only a later volatile *read*
  of the local does, at the cost of a reload.
- **A returned class pointer used once is dereferenced immediately.** `GetCarLinearSpeed_43A240()` returns its
  `Fix16` through a hidden pointer in `eax`. With a single use (`speed = call()` or `call().mValue` in an
  expression) the load `[eax]` carries WAR edges to everything that redefines `eax` and issues right after the call.
  The original of `HandleCarTireScrubSound_418720` copies the pointer (`mov %eax,%ecx`) and loads it after the
  divisor's `cltd`; VC6 only copies the pointer when it has two uses, e.g. `operator/=` applied to the temporary
  through an inline's `Fix16&` parameter (load and store back), which then leaves a store the original lacks.
  `operator/=` evaluates the divisor first, `operator/` the dividend first (the matched sibling 0x418940 shows the
  latter), so TireScrub's original is a `/=` whose dividend is read through a kept pointer with no store back.

## Functions, thunks and calling conventions

**A "void" function whose return tails disagree on `eax` may return a value.** If one exit keeps the index in `eax`
and computes the address in another register while a second exit overwrites `eax`, the first exit probably returns
that value and the other returns nothing (C4715 silenced). `ExplosionPool::FreeLowestPriority_543690`, 12 -> 0.

**An EH frame for a member in only one owner's ctor.** If one class's ctor has an EH frame for
a member and the other owners of that member type have none, the member's type has a
destructor only there: give that member a derived type with an empty destructor
(`SpriteList_4_dtor` in `char.hpp`, `Char::ctor_544FF0`). An empty destructor on `SpriteList`
itself adds frames to the `Car`, `Object_5C` and `WeaponManager` ctors and dtors.

**A store through a reference keeps a later load after it.** Clearing a bitfield through an
inline helper that takes the bitfield by reference stops VC6 from hoisting the next field load
above the store (`Ped::Deallocate_45EB60`).

**`mov $1,%eax` in the callee but `test %al,%al` in the caller.** That's an `s32` (BOOL-style)
return, cast to `u8` at the call: `if ((u8)IsAngleWithinTolerance_405E20(...) || (u8)IsAngleWithinTolerance_405E20(...))`. With a
`bool` return, VC6 emits `mov $1,%al` in the callee instead (`IsAngleWithinTolerance_405E20`, `ClampAngleAroundTarget_405E80`).

**A member that ignores `ecx`.** `ScriptManager::SetGeneratorTypeForCar_511A70` is called with
`ecx = gScriptManager_6F8060`, but reads the global (`mov 0x6F8060,%eax`) instead of `this`.
Write the body against the global. Similarly, `Police::UpdatePursuitTargets_56FBD0` calls
`gPolice_7B8_6FEE40->DispatchNewCrewToPursuit_56FAA0(...)` and writes `gPolice_7B8_6FEE40->field_65C` while using
`this` for everything else.

**A byte load from a live parameter's slot is an uninitialised local.** In
`sound_obj::HandlePedVoiceEvent_423080`, `mov 0x1C(%esp),%bl` (the `Sound_Params*`
argument) on the player path is the `bTank` flag. Only the non-player path assigns it, and VC6
reads the "value" from wherever the variable's home is. Declare it without an initialiser and
assign it on the one path.

**Tail-call thunks.** A tiny original function that is just `mov ...,%ecx; jmp <addr>` or
`if (x) jmp A; else jmp B` means the real code is a separate function the decomp had
inlined. Split the body into its own function at the jump target address and call it:
`Game::TogglePause_4B9700` calls `Pause_4B96B0`/`Unpause_4B96C0`,
`Car::GetEffectiveDriver_43E990` calls `Trailer::GetTruckCabDriver_407B80`. Add the new
address to the csv (see the top of this file).

**A "member" that doesn't use `this` may be static `__stdcall`.** If the caller overwrites
`ecx` with the argument just before the call (`mov 0x3C(%eax),%ecx; push %ecx; call`) and the
callee ends in `ret $N` without reading `ecx`, declare it `static ... __stdcall`
(`Object::GetExplosionTypeForItemDefinition_526830`, which fixed its caller `TriggerCarExplosionIfApplicable_526790`).

**A variadic member is `__cdecl` with `this` on the stack.** A plain `ret` hints at `...`.

**A function with no parameters can still be `__stdcall`, and it changes the schedule.** `ret` is the same
either way, but in a `__cdecl` function VC6's scheduler gives the instructions after a call no call-clobber
latency: the first write of `eax`/`ecx`/`edx` after the call is ready at once instead of 2 cycles later
(`Scripts/x87_sched/sched.sh -r` prints the edge latencies as `sN/lat`). The symptom is a load into one of
those registers scheduled right after a call where the original puts something else first: a `push $imm`,
a `lea` or a global load into another register. `GetLayout_4D6000` (`lea &Buffer` before the KLID byte loads)
and `SetWindowedMode_5D9510` (`push $0x316` before the rect loads) matched once declared `__stdcall`, like
their matched neighbours (`UpdateWinXY_5D8E70`); no other change was needed.

**Duplicate helper copies.** The original has two identical copies of some small functions. For the `Fix16(int)`
constructor they are really two constructors: `0x4369F0` is `Fix16(s32)` and `0x4926F0` is `Fix16(u32)`, with
identical code. Passing a `u32` where the original calls `0x4926F0` matched `Hud_PauseScreen::DrawPause_5D63B0`; the
same applies to `Hud_CarName::DrawCarName_5D4A10`, `DrawBrief_5D3B80` and `RollingDigitCounter::DrawDigitsLeftAligned_492430`
(all matched) and probably `DrawPlayerStatsHelper_5D61A0`. Check the other duplicate pairs for a type difference before assuming they can't match.

**EH state stores between member destructor calls.** If the original calls several member
destructors in a row without the `movb $N,X(%esp)` state stores between them, VC6 knew
those destructors can't throw. It only knows that if their (empty) bodies come earlier in
the same TU, so define the destructor after them
(`PlyDat::~PlyDat` after `~HighScoreTable`).

**Array construction: inline loop vs `??_H`.** For an array of objects with a constructor,
VC6 calls `vector constructor iterator` (`??_H`) when the constructor is out of line, and
writes an inline loop when the constructor is an inline function whose body it can see
(calling it, or inlining it when it's small enough). `CarManager::ctor_4469F0` has the inline
loop for `CarAI`.

**Per-TU constants inside an inline ctor.** When the original's inline ctor reads constants of the
caller's own TU (car.cpp's zero `Ang16`/`Fix16`), an inline overload that takes them as parameters
reproduces it: `new Sprite(kAngZero_67791C, gFix16_6777CC)` matched `CarManager::ctor_4469F0`.

**Inline `memset` of 12 bytes.** `lea X(%esi),%ecx; xor %eax,%eax; mov %eax,(%ecx); mov %eax,4(%ecx);
mov %eax,8(%ecx)` with a second zero register is `memset(arr, 0, sizeof(arr))`, not three
stores (`Player::~Player`).

**An EH frame missing from a destructor:** `<new>` declares `operator delete` as `throw()`,
so don't include C++ std headers from widely used headers.

### Per-file compiler flags are real

Checked 2026-10-01: dropping either per-file flag in `cmake/vc6.cmake` breaks every matched
function in that file.

- **`FpsCounter.cpp` with `/GX-`.** The ctor builds five `ProfilerTimer`
  members that have real dtors, yet the original ctor has no EH frame. Under `/GX`, VC6 can't
  drop that frame, so the file really was built without exception handling.
- **`gbh_graphics.cpp` with `/Od /ZI`.** The DLL loader there is a debug / edit-and-continue
  build. In contrast, the similar `DMA_Video_LoadDll_5EB970` in dma_video.cpp is optimised.

When a whole file looks unoptimised, or lacks EH frames it should have, suspect a per-file
flag before rewriting the code.

### Use the existing inline helper, not its expansion

Writing out what an inline helper does is not the same as calling it. The inliner counts the
call, and that changes how later `*` / unary `-` calls get inlined and how registers are
allocated. `x' = x*cos + y*sin; y' = -old_x*sin + y*cos` written by hand in the `Particle_4C`
burst functions scored about 0.45. Replacing it with `Fix16_Point::RotateByAngle_40F6B0(angle)`
gave about 0.70 (`UpdateDirectedBurst_state_13_14_36_539480`, `UpdateCircularBurst_state_5_539890`,
`UpdateSkidOrScrapeSpark_state_40_41_53A280`). It is not always better:
`UpdateDirectedProjectile_state_3_12_5384C0` dropped slightly. Before hand-writing maths,
grep `Fix16_Point.hpp`, `fix16.hpp` and `ang16.hpp` for an inline that does it.

### Let the 9.6f version show the structure and the inlines

`docs/inlines_96f.md` lists, per function, the 9.6f calls that 10.5 inlined. The 9.6f code is
not the same compiler and never has to match, but it is often the same source, so it shows
which helper was called and in which order things happened:

- `PoliceCrew::TryDespawnFinishedCrew_571540`: one branch open-coded the despawn check that 9.6f calls as
  `Car::MarkForDespawn_421470`, and every path stored `field_28` before `field_2C`.
- `Firefighter::CheckAbortConditions_4A7FC0`: 9.6f compares `get_car_velocity_4211C0()`, which is
  `GetLength_41E260`, not the `GetLength_453590` the source used.
- `Hud_ChatInput::DrawChatMessages_5D16B0`: 9.6f calls the line spacing wrapper (0x4539B0),
  which 10.5 inlines (`GetLineSpacingFromFontType_5D7700_inlined`).

**A WIP with no 9.6f partner may just be unpaired.** `match_96f.py` leaves some functions unpaired
or pairs them with themselves, so their inlines never show up in `docs/inlines_96f.md`. The 9.6f
function between the 9.6f versions of the 10.5 neighbours, or the call at the same position in each
paired caller, usually finds it. `Char::TurnToFreeAdjacentFace_54C3E0` (two switches that are one inline with
cases 1, 3, 2, 4) and `sound_obj::HandleTrainStationSound_414710` matched that way; see `docs/match_attempts.md`.

**A helper path that folds away can still place blocks.** In `HandleTrainStationSound_414710`, 9.6f calls a
get-and-clear helper twice: when the first returns null, the second copy (same field, already
cleared) is tried before `return`. VC6 folds the second read to 0, but the early `return` it
leaves is what makes the failure branches share the success path's epilogue.

**Inline bodies in a widely included header can change other TUs.** Adding two small inline
methods to `char.hpp` (reached from `MapRenderer.cpp` through other headers) changed register
choices in three matched `MapRenderer` draw functions, with no call to them. With the bodies in
`char.cpp` (only the declaration in the class), everything matched. Run a full build after
touching a shared header.

**A getter that returns a copy is not a reference getter.** The 9.6f `Fix16_Rect` getters
(0x45ADA0-0x45ADD0) return a `Fix16` by value. Returning `Fix16&` gave different scheduling of
the four rect reads in `Map_0x370::AllBlocksInRectHaveSlopeBits_4E4820`; by value, read in the original order (left,
right, top, bottom), it matched. Check the 9.6f getter's `ret $4` and hidden return pointer.
Reading the sides through the by-value getters also fixed the argument-copy slots and the inline
budget of `SpriteShape::DrawCollisionBox_5A4DA0`.

**A missing EH state store can mean the wrong callee.** `ApplyTurningForce_55F020` lacked the
`movb $1,N(%esp)` before multiplying the `NormalizeSafe_442AD0()` temporary. The source used the
inline `Fix16_Point::operator*(Fix16&)` (called out of line, but its body is visible, so VC6
knows it can't throw); the original calls the exported `Multiply_438FE0`. Check the call target
address against the csv before chasing the state store.

**Trivial getters and setters are free; a by-value `Fix16` setter is not.** Replacing a raw
field access with a one-line inline helper (a scalar or pointer field get/set, `field == K`)
left the code of every matching function unchanged, so those can be used wherever 9.6f calls
them. Adding these helpers made `Object::InheritMotionFromSprite_526B40` match (`Sprite::GetType_416B40`,
`Char::get_velocity_41B080`, `Sprite::SetDrawLayer_40F7B0`). The exception is
`Char::SetVelocity_433920(Fix16)`: as a by-value `Fix16` parameter it changed six matching
`Ped` functions (`WalkToTargetPoint_46C770` and others), although 9.6f calls it there. Those keep the plain
assignment for now. `SetVelocityByRef_433920` (by reference) changes register choice later in the
function and matched `Ped::EnterCarStateMachine_46BDC0` and `ExitCarStateMachine_46C250`.

**Adding unused inline methods to a header can still move code in other TUs.** Ten small
`field_A6` bit helpers added to `Car.hpp` (for `CarAI::PlanTurnAtNextJunction_447710`) leave every
`MATCH_FUNC` alone but make five `MapRenderer.cpp` WIPs (`Draw3SidedDiagonal*`,
`Draw4SidedDiagonal*`) 2 to 4 lines worse, by swapping the operands of one `lea`.
`MapRenderer.cpp` gets `Car.hpp` through `Camera.hpp` and never calls the helpers. So when a
WIP's register choice is close, the set of inline functions VC6 has seen in the TU is a
suspect too, not just the ones it uses.
Removing an unused inline can move code the same way (deleting the unused
`Fix16_Point::GetLength_no_sqrt_inline` breaks `Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0`), so deleting
dead inlines from a shared header needs a full build too, and for a near-miss WIP adding or removing an unrelated unused inline in an
included header is a (blind) knob worth trying.

**A by-reference inline helper changes the load order.** When 9.6f calls a helper that takes
its operands by reference (`MaxAbsDistance_42A6B0(Fix16&, ...)`), VC6 10.5 inlines it but still
loads all the operands before computing, where the open-coded form interleaves loads and
subtractions. `SpriteList::TakeClosestSprite_5A6EA0` matches with the plain
`distance = Fix16::MaxAbsDistance_42A6B0(...)` (an earlier file-local copy wrote the result through an
out parameter; that turned out not to be needed).

**Search loops: put the unlink inside the loop body.** `Car::AttachTrailer_4427A0` matched
once the search-then-unlink was one `for (p = head; p; p = p->mpNext)` loop with the unlink and
the `return` in its body, which gives the original's `pLast = 0` before the null test.

**Even a global's name can change code.** Renaming `word_70643E` to `gChatFont_70643E`, with
every token of `Hud.cpp` and its headers otherwise the same, makes
`Hud_ChatInput::DrawChatMessages_5D16B0` load the `u16` global with a 32-bit `mov` (`%eax`
instead of `%ax`), so it stops matching. With the old name it matches again. So when a
rename branch is merged, `compare_builds.py` still has to run, and a global can keep its
`word_`/`dword_` name, with a comment, where the new name changes the code.

Why (Oct 7): VC6 copies a 2-byte integer (`u16`, `s16`, `wchar_t`, or an element of an array of them) from a global
**defined in the same TU** into a 4-byte stack slot (an inlined by-value parameter, a local copy) with a 32-bit move
when the address is 4-aligned: `mov eax, DWORD PTR g` / `mov [esp+x], eax` instead of `mov ax` / `mov [esp+x], ax`.
It knows the alignment from the global's offset in the object's `.bss`/`.data`, and VC6 lays out a TU's globals in
an order set by their **names**. Renaming `word_70643E` moved it from `.bss+0x2` to `.bss+0x250`, so the copy in
`DrawChatMessages_5D16B0` widened.

The order (reversed Oct 7): C1XX hashes each identifier with `h = 4*h + c + (h >> 4)` (its lexer, `0x10409122`) and
keeps the file scope's symbols in a 1024-bucket table indexed by `((h >> 16) ^ h) & 0x3FF`. It writes them to the IL
in bucket order, and C2 (`0x107320D4`, reading them back with `0x1073239D`) assigns `.bss` offsets in the order it
reads them. So `.bss` holds, in this order:

1. every uninitialized global and every global with a constructor (`Fix16 k = Fix16(1)`, `Ang16`), sorted by
   bucket; two names in the same bucket come out with the later declaration first;
2. globals initialized to zero (`u8 x = 0;`), in declaration order;
3. function-local statics (the `logged` flags of `NOT_IMPLEMENTED`/`WIP_IMPLEMENTED`).

`.data` (non-zero initializers) is in declaration order. Items are packed with their natural alignment (bytes at any
offset, 2-byte values at even ones, pointers, ints and `Fix16` at 4). Our build
also has `DEFINE_GLOBAL`'s `const GlobalRef gRef_<name>_<addr>` objects (12 bytes, with a constructor) in run 1,
sorted by their own names, which the original didn't have, so our offsets differ from the original's even with the
original's names. Checked on the build: 90 of the 95 objects with `.bss` follow these rules exactly, and the other
five only differ in run 2 and 3 entries. `global_align_check.py --key <name>...` prints a name's bucket, so you can
see where a rename will land among a TU's globals before rebuilding. The original
global is at `0x70643E`, 2 mod 4, so the original never widens it. Probes (`Scripts/regalloc/`-style, one TU):

| Global | Copy to a stack temp |
|---|---|
| `u16`/`s16` defined in the TU at offset 0 mod 4 | `mov eax, DWORD PTR` |
| the same at offset 2 mod 4 | `mov ax, WORD PTR` |
| `extern u16` (defined elsewhere) | `mov ax, WORD PTR` (alignment unknown) |
| `u16 arr[4]` at offset 4, `arr[2]` | `mov eax, DWORD PTR arr+4` |
| `u8` at offset 4, 2-byte struct at offset 2 | byte / word moves |

`Scripts/bin_comp/global_align_check.py` lists every 16-bit global whose object offset (mod 4) disagrees with its
original address (from the `_gRef_` symbol `DEFINE_GLOBAL` emits): 29 in the current build. They only matter in
functions that copy the global as above. When the original keeps the word moves (address 2 mod 4), defining the global
in a different TU than its users always gives them; when it widens, the global has to stay in the TU at a 4-aligned
offset, which a name (its bucket), an `= 0` initializer (run 2) or a neighbour's name gives. Run the checker after
renames.

Bytes widen too when zero-extended to `int`: a `u8` global defined in the TU at a 4-aligned `.bss` offset is read
as `mov g,%eax; and $0xFF,%eax`, elsewhere as `xor %eax,%eax; mov g,%al` (`gTrainStopCount_6FEFFC` in
`InitStationsLinkedList_5793E0`, whose name was picked for its bucket; `gNameCompareLen_6FF158` in
`SetupTrainAndBusStops_5794B0`). The checker only looks at 16-bit globals.

**A struct global and a plain one allocate registers differently.** `SetupTrainAndBusStops_5794B0` keeps 0 in
`%ebp` (and `this` on the stack) only when the station list and its count are struct globals
(`TrainStationList`, `TrainStopCount`); as a plain array and a plain `u8`, with the same code otherwise, it
puts `this` in `%ebp` and uses immediate zeros. One wrapper alone is not enough.

**Two different callees for the same constructor mean two types.** If the original calls one
`Fix16` constructor twice and you call two, an argument has the wrong type (a `u16` position
that went through `Fix16(u16)` instead of `Fix16(s32)`, `DrawChatMessages_5D16B0`).

### Big functions run out of inline expansions

**The exact rule is known: see [`Scripts/inline_budget/README.md`](../Scripts/inline_budget/README.md).**
In short, a function's budget is `clamp(2 * size, 1000, 35000)` in front-end size units (`Fix16`
`operator*` is 57, `Abs` 64, `MaxAbsDistance_42A6B0` 123). Call sites are walked in evaluation order
(arguments right to left). Callees of size <= 40 are free; a bigger one is inlined if it fits and is
charged its size. Its own nested calls only get `budget / sites_left`, where `sites_left` counts every
remaining candidate, free ones included. So an inline's nested helpers (`Abs`, unary `-`) go out of
line at one call site and not at the next, and a getter versus a field access later in the function
can move a cut-off. `Scripts/inline_budget/inl.sh <file.cpp> <function>` prints every site's decision,
size and budget; `inlsim.py --scan/--extra` says how much caller size, or how many sites, the
original's cut-off needs.

**Don't write per-call-site variants of an inline** (`*_ool`, `*OOL*`, `*_forced`, explicit
`Multiply_408680` calls in place of `*`). Write the one natural inline (checked against its 9.6f copy)
and find the source difference that moves the cut-off. With the 9.6f-verified
`MaxAbsDistance_42A6B0` (by reference, `Fix16 d; d = a - b;`), one inline reproduces the hand variants
in `Explosion::ApplyBlastDamage_541850`, all 16 `CarAI` sites and
`Sprite::MinDistanceToAnySpriteBBoxCorner_5A22B0`. `Firefighter::Update_4A81F0` also needed field
accesses in place of the `GetDriver_4118B0` getters (fewer free sites after the call), and
`EmergencyCrew::UpdateStateMachine_5CBD50` the 9.6f `ClearGroupAndGroupIdx_403A30` call (one more).

The older notes below (which calls lose, "freeing budget brings inlines back", "a ternary costs less")
all follow from this rule.

Example: past the limit a call stays a real call, for example `call ??GFix16@@QBE?AV0@ABV0@@Z`
(`Fix16::operator-`) where the original has `sub %ecx,%eax`. In
`Map_0x370::AdvanceAlongRailwayChecked_4E7190` three `operator-` calls were left out of line until two helper inlines
were written out by hand (score 825 -> 196). If a big function calls an inline that its
smaller sibling inlines fine, count the inline helpers you added that the original may not have
had. Writing a small check out
by hand can free budget for a later expression (`CarManager::DoGetNearestCarFromCoord_444FC0`: the train
check written out let `x + y` inline).

**`__forceinline` on the innermost helper only.** Past the budget, a `Fix16` inline nested inside a
file-local inline helper goes out of line. `__forceinline` on the innermost helper (an `Abs`) brings it
back; on the outer helper it doesn't (`Firefighter::Update_4A81F0`, with a file-local 9.6f
`MaxAbsDistance_42A6B0`).

**An inline that writes through a reference keeps the target in a register.**
`p = GetBlock(x, y, z)` with an inline that returns its own local spilled `pBlock` to the stack
in `Map_0x370::AdvanceAlongRailway_4E6660`. `SetBlock(pBlock, x, y, z)`, which assigns `pBlock` in both lookups,
gave the original's `mov %eax,%edi` after each `GetBlock_4DFE10` and fixed the whole register
allocation (0.56 -> 0.99). The opposite holds for a value that must not be constant-propagated:
`if (d != want) d = 0; if (!d)` folds into one `cmp`, but the original's
`cmp; je; xor; test; jne` comes from an inline that returns `d`.

**Temporaries share slots, named locals don't.** A named `Ang16 back(...)` and a named
`Fix16 found_z` each got their own stack slot, so the frame was 4-8 bytes too big. The original
puts both in slots it reuses, including the dead `dist` parameter's slot. A temporary
(`GetAngleFace_4F78F0(Ang16(...).Normalized_406C20())`, an inline that returns `*this`) and a
block-scoped `{ Fix16 found_z; ... }` gave the original's frame (`Map_0x370::AdvanceAlongRailway_4E6660`).

**A by-value inline argument built only from temporaries is built late.** VC6 delays building an
inline's by-value result argument until after later call arguments only when it is constructed
directly from temporaries: `Fix16::Add_ref(Fix16(u8), Fix16(global))` returns `Fix16(a + b, 0)`
and gets built after a nested call, while the member `operator+` (which computes a local first) is
always built early. The original keeps the u8 coordinate and a copy of the global across the call,
which also makes its frame bigger (`PublicTransport::SpawnTrainsFromStations_578860`).

**Variables shared by two mirrored branches.** When two branches do the same work along x or along y,
the original may name its locals by axis and use them in both branches. In
`PoliceRoadblock::CreateRoadblock_575FF0` one function-scope `width` gave the original's shared
width-as-int stack slot, and function-scope `x_start`/`y_start` (the rect's min corner, the fixed axis
copied at the top of each branch) gave the match. VC6 keeps one int widening temp per variable and
creates them in reverse order of each variable's first int use in the source. A commutative `lea`
puts the operand with the older temp first, and its result takes that operand's register. With a
per-branch `x_start`, the x-branch's `x_start + width + 1` had the operands the other way round
from the y-branch, which moved every register in the branch. A single shared `start` fixed the
registers but not the slots: slot order counts memory references per variable, so one `start`
(4 refs) sorted ahead of `pCar` where the original's two variables (2 refs each) didn't. Tools:
`Scripts/regalloc/opdump.py` shows the operand order, `slotlog.py` the slot list.

**An implicit conversion into a by-value argument calls the constructor out of line.**
`Call(98, 179)` to a function taking `Fix16` by value builds each argument in its stack slot
with `mov %esp,%ecx; push $98; call Fix16::FromInt_4369F0` (the `Fix16(s32)` constructor out of
line), while `Call(Fix16(98), Fix16(179))` gets the constructor inlined and the constant folded.
The two spellings gave score 0 against 1123 on the 5 KB `NoRefs_sub_5B1170`. The same goes for
a `u8` passed to a `Fix16` parameter (`FromInt_45C4E0`, the roadblock barriers' z in
`PoliceRoadblock::CreateRoadblock_575FF0`). When the original has `FromInt_...` calls right
before a call, pass the plain value.

**Out-of-line operator copies are functions too.** Functions that run out of inline expansions call
real copies of the `Fix16` inline operators: `operator-` at 0x436A00, `operator/` at 0x436A20,
`<`/`>` at 0x451670/0x451690, `/=`, `*=` and `*(const s32&)` at 0x539F90, 0x562430 and 0x561DB0.
Each is matched as an `EXPORT` member with the operator's body (`Fix16::Subtract_436A00`, ...),
like `Add_408660` and `Multiply_408680`. The `Fix16(s32)` constructor copies (0x41B480, 0x4369F0,
0x4926F0) can't be written that way.

**Parameters reused as working variables.** If the original stores a computed value into a
parameter's stack slot and keeps another parameter in a register for the whole function, the
source probably reassigned the parameters (`x2 -= x1; y2 -= y1;`, then `y2` becomes the y step).
Locals for the same values gave a register rotation (`DrawDebugLine_5D7DD0`).

**Keep VC6 from folding a known zero.** `if (n == 0) { step = n; } else { step = d / n; }`
gets the zero folded, and VC6 then keeps 0 in a register for the other zero tests. The original's
`test`/`mov %ecx,...` came from a small inline returning `count` for a zero count
(`StepFor_5D7DD0`).

Not checked yet: `CarAI.cpp` has many `sine_40F500(a) * r` / `cosine_40F520(a) * r` pairs
that may be `FromPolar_41E210` or `Ang16::PolarToCartesian_41FC20`.


Before blaming the budget, check whether the out-of-line calls look written by name. In
`Trailer::GetHitchPosition_407BD0` the rotation's y line calls `Negate_4086A0`, `Multiply_408680` and the
out-of-line `operator+` (0x408660) while the x line is inlined; writing those calls explicitly
kept the rest inlined (0.476 -> 0.843). It matched `Crane::ComputeHookPos_47E620` and
`_47E730`. `GetDoorWorldPos_43B420` has the same shape, and it may help `fire_truck_gun_5E0E70`
and the `EmitBloodBurst`/`EmitWaterSplash` siblings.

**Write the operators, not the named copies.** An operator the budget leaves out of line calls the COMDAT
copy, which matches (see `inline_aliases.csv` above). A named call (`Multiply_408680`, a `*_ool` helper) is
no inline site: it isn't charged and doesn't count in `sites_left`, so it pins one call out of line without
moving the others. Named calls remain where our budget doesn't give the original's cut-off, for example the
Crane rotations (nested budget 214 or 204 where the original needs 223..264 or 208..222). Check with `inl.sh`
first: `SpriteShape::UpdateRotatedBoundingBox_5A3550` matched with four plain `RotateByAngle_40F6B0` calls, and
in `Trailer::GetHitchPosition_407BD0` the plain call gives the original's cut-offs (only the x/y load order differs).

**No jump table and compares in source order mean an if-chain, not a switch.** If the original
tests the value in one else-if chain (14, 9, 3, 6, 2||11, ...) and builds no jump table, write the
chain; a switch reorders the compares (`Frontend::ChangeMenuPage_4B3170`).

**`case 1:` sharing a label with `default:` loses its test.** VC6 drops the compare for a case that
falls into `default`. Give it its own body, even an identical one, to keep it in the compare chain
(`Char::UpdateAnimState_546360`).

**One shared loop counter and flag across separate loops.** Separate variables get separate stack
slots; reusing one `u8 idx` for four loops and one flag for several checks gave the original's frame
(`EmergencyCrew::UpdateStateMachine_5CBD50`).

**Write switch cases in jump-table order and let VC6 merge the tails.** It merges shared tails
itself, even across different call arguments (`push 1; jmp` into a shared call). Gotos into another
case's block wreck register allocation (`Frontend::UpdatePageFromUserInput_4AE2D0`).

**Test the in-range case first.** `if (v >= lo && v <= hi) mid; else if (v < lo) A; else B;` gives
`cmp lo; jl A; cmp hi; jg B` with `mid` as the fallthrough (`CarAI::AlignToLaneCenter_44AF00`).

**A `dec; jne` countdown loop needs an int counter.** A u8 counter gives a compare instead
(`TrafficLight::Init_5C1D00`).

**A u8 min against a constant, written inline.** Two arms that each zero-extend and double with a
byte compare come from `x < 63 ? x : 63` written out; an s32 or u8 `Min` helper gives another shape
(`sound_obj::ProcessActiveQueues_41AB80`).

**`f() ? false : true` gives `test/sete`; `!f()` gives `neg/sbb/inc`.** A flat if chain lets VC6
thread repeated register tests, which can move a case to the end of the function as in the original
(`PathFinder::CanMoveToAdjacentTile_554110`).

- **`x += k` is free, `x = x + k` is charged.** `Fix16::operator+=` is below the free-inline size
  (40), `operator+`/`operator-` cost 52 each. Six coordinate adjustments written `gXCoord = gXCoord + k` /
  `- k` in the `DrawGradientSlope*` functions (4F0420, 4F1660, 4F22F0, 4F33B0) use up the budget that
  sends the last `ProjectVert_4EB940` call's two sums out of line (`Add_408660` with the return slot's
  address pushed last), as in 10.5. `+=` left them inlined (`lea`/`add`). `inl.sh` shows the budget at the
  site; the forms are indistinguishable in the code they produce on their own.
- **A `u16 side_word` declared at the top of the function kept its slot for the whole function**; the
  original reused it for a later temporary (frame 0x18 vs 0x14), so it was declared inside each
  `if` block. Statement order next to it mattered too: the adjustment before the `side_word =`
  assignment keeps `eax` live and the add goes through `ecx`/`edx` (same functions).
- **Which of two equal-weight operands of an inlined x87 product is loaded first depends on the
  function**, not the helper: with the same inlined `ProjectVert_46BC70`, 10.5 loads x first in
  `DrawGradientSlopeNorthwards`/`Westwards` and `field_60` first in `Southwards`/`Eastwards` (and in the
  out-of-line copy 4EB940). We reproduce the tie-break in 3 of the 4 and so far not in Westwards (not
  the name, a constant or the block order; removing a whole block flips it), hence the two helper copies
  `VertProjector2`/`VertProjector3` that make the right operand heavier (one more parenthesis). The
  rounding node (an `f32` local) between `fildl` and `fmuls` is what moves the next vertex's `idiv` ahead
  of the `fmuls`; parentheses alone (nodes after the `fmuls`) can't.

### Inline calls and EH states (`/GX`)

Found by tracing C2.DLL (see `Scripts/inline_budget/`); the instrumented compiler logs these as `@I ABORT`.

- **An inline returning a class with a destructor by value is never expanded.** VC6 accepts and
  charges the site like any other (budget and total), then sees the hidden `___$ReturnUdt` and calls
  the out-of-line copy instead (C2 `0x1073b7f7`, only under `/GX`). No nested sites are walked. This
  covers every `Fix16_Point` operator (`+`, `-`, `*`, unary `-`) and the `*Inl` helpers that return a
  `Fix16_Point`: each such site costs 77-81 of budget, counts as a site, and is always a call.
  `inltree.py` shows these sites as `CALL(udt)`. A helper that 10.5 expands inline (for example
  `Camera::WorldToScreen_40CFC0`) therefore cannot return `Fix16_Point`.
- **Destructor sites count.** Every local or temporary with a destructor adds a free destructor site
  at its scope exit, which shrinks `budget / sites_left` for the sites before it.
- **State numbers (probes, Oct 7).** Every object with a destructor, named local or temporary, gets the next
  state number in source order of its construction, counting from 0 over the whole function. Numbers are never
  reused: `if (k) { D a; } else { D b; } D c;` gives a = 0, b = 1, c = 2. Before a destructor call the state goes
  back to the enclosing object's number (or -1). A temporary gets its number where the expression creates it
  (`D a; f(mk().v); D c;`: a = 0, the `mk()` temporary 1, c = 2), and a local in a loop body has one number for
  all iterations. The store is `mov DWORD PTR __$EHRec$[..], N` when the state before it on that path is -1 (the
  entry, or after the last destructor of a branch) and `mov BYTE PTR` otherwise, since then only the low byte
  changes. So an extra or missing `movb`/`movl` usually means one more or one fewer object with a destructor
  before that point, in source order.
- **No EH state store for a call C2 knows can't throw.** A callee marked `throw()`, or one already
  compiled earlier in this TU whose remaining calls are all nothrow, gets no `mov [ebp-4], N` around
  the call (C2 `0x1073c543`, used at `0x10758678`). C2 compiles a header inline's out-of-line copy
  right after the first function that calls it, so later callers lose their state stores while earlier
  ones keep them.
  The same knowledge also drops ordinary stores to an EH-registered local: in
  `Camera::ApplyCarVelocityCameraOffset_436200` the original stores `offset.x` (inline `FromPolar_41E210`)
  before the second out-of-line `Fix16::operator*` call and drops the dead `offset.y` store. Ours dropped both
  once `IsCoordsPosVisible_435A70` (through `WorldToScreen_40CFC0`) had made VC6 compile the operator's copy.
  Defining 436200 above 435A70 matched it (3305 -> 3306); a scratch copy where 435A70 doesn't call the copy
  out of line also matched, so it is only that compile.
- **An inline defined after its callers keeps every caller's state stores.** C2 can only compile a header
  inline's out-of-line copy once its body has been seen, so when the body comes after the callers (an
  out-of-class definition at the end of the TU) the copy is compiled at the end and no caller learns it
  can't throw. The call is still an inline site for the budget. Tested on Weapon (Oct 7): with
  `Fix16_Point::operator+` defined at the end of the TU, the plain `operator+` matches in both
  `fire_truck_flamethrower_5E0B10` and `fire_truck_gun_5E0E70` (and `tank_main_gun_5E10E0` still matches);
  defined in the class or at the bottom of `Fix16_Point.hpp`, the second caller loses its `movb` stores.
  In 10.5 all six Weapon callers of 0x40AC50 keep them, so its body wasn't seen before them; how the
  original source arranged that (a late `.inl`, operators at the end of the file) can't be told from the
  binary. The repo still uses the named `EXPORT` copy (`Add_40AC50`) for this.
- **But the named calls are not late inlines either (Oct 7).** Replacing every `Add_40AC50`/`Sub_40AC80` call
  in the 7 TUs that use them with an inline of the same body: defined in the class, 10 matched functions
  fail (tank_main_gun, army_gun_jeep, Crane::ComputeHookPolar lose their EH stores; others the
  budget); defined at the end of each TU, 5 fail, all by the inline budget alone (`inl.sh`: the extra
  81-unit `CALL(udt)` site flips `Fix16::operator+/-`, or `RotateByAngle_40F6B0` in Trailer 407CE0), and
  fire_truck_flamethrower only because of its compensating `IsTargetHit_41CC70()`. So in smg_5DDD20,
  SpawnSkidSegment_55D200, SpawnCabAndTrailerHelper_408370 and Trailer::UpdateTrailerAlignment_407CE0 the
  add/sub costs no budget: an ordinary named function, as the repo has it. The likeliest original: a real
  `Fix16_Point.cpp` with named non-inline methods (10.5 0x40AC50 add, 0x40AC80 sub, 0x40ACB0 negate,
  0x40ACD0 atan2 back to back) plus the inline operators, whose identical out-of-line copies the linker
  folded onto them; fire_truck_gun_5E0E70 is then the one Weapon caller that used the operator. 9.6f
  has a single copy (0x40F5C0), which fits either way.
- **No single rule fits the `Fix16_Point` add/sub yet (Oct 7).** 10.5's linker doesn't fold identical
  functions (identical ctor/dtor bodies, and three `Fix16(int)` copies 0x41B480/0x4369F0/0x4926F0, sit at
  different addresses; 9.6f has six identical `Fix16::to_int` copies), so the single 0x40AC50 means one
  add function, not a named method plus a folded operator copy. Replacing the 33 named `Add_40AC50`/
  `Sub_40AC80` calls in the 7 TUs that use them: inline in class 3294/3304, inline defined at the end of the
  TU 3299, `__forceinline` (free site) in class 3295, `__forceinline` at the end 3300 (left: smg_5DDD20,
  SpawnSkidSegment_55D200, SpawnCabAndTrailerHelper_408370 and the flamethrower, which want no site at
  all). Making `operator+`/`operator-` ordinary functions instead: 3289 (15 functions that use the operators
  need inline sites). Some functions need a site and others none, inside one original TU (CarPhysics
  55D200 vs 561380), so the repo's mix of operators and named calls stays.
- **`Fix16` named calls are the operators' budget copies.** In paired functions 10.5's out-of-line
  `Add_408660` lines up with 9.6f's `sum_401B20` (operator+), not with `add_40E530` (the `+=` shape), so
  there's no second named add in the source. Turning every named `Add_408660`/`Multiply_408680`/
  `Negate_4086A0`/`Subtract_436A00`/`Divide_436A20` call into an inline site with the operator's body keeps
  9 of the 41 matched functions that use them and breaks 32 (3272/3304): with our operator sizes the budget
  model doesn't give those cut-offs, the open contradiction described below.
- **Searching the budget inputs (Oct 7, `Scripts/inline_budget/opsearch.py`).** All 113 TUs logged with the
  instrumented C2 (inlsim reproduces 31,846 of 31,849 decisions), once as they are and once with every
  named Fix16 call made an inline site with the operator's body. Target per matched function: the
  original's calls to 0x408660/0x408680/0x4086A0/0x436A00/0x436A20 counted from 10.5, and the other
  out-of-line calls as now. Of the 405 matched functions with Fix16 operator sites, 366 come out right
  with today's sizes; no size of `+`, `*`, `-`, unary `-` or `/`, alone, in pairs or 4,000 random joint
  settings, does better, and no single size change of any of the 91 inline helpers above an operator site
  gains more than one. Of the 39 left, 25 have the named calls at the top level of the function, most of
  them under 500 FE units (budget clamped to 1000), where nothing can run out: the original's operators
  there sat inside inline helpers our source writes out (Crane ComputeHookPos, the Explosion states,
  UpdateCenterOfMassPoint ...: a recovered helper, likely a rotate or polar one, per function). The
  other 14 go through our hand-written helper variants (`RotateByAngle_40F6B0_all_out_of_line`,
  `GetLength_out_of_line_x_squared`, `PolarToCartesian_OutOfLineMul`, ...); swapping them for the plain
  helpers with the operators as sites gives 3268/3304, no better. So the operator sizes are right and the
  named calls stand in for missing or misshaped helpers, function by function.
- **Precompiled headers don't explain it.** An earlier note here said 10.5's `/Yu` compiled header inline
  copies late. A `/Yc`//`/Yu` build of Weapon.cpp, with a PCH holding only the Fix16/Ang16/Fix16_Point
  headers or every header the file includes, gives exactly the same code as no PCH (our compiler is the
  original's: C2 12.00.8799, as in the Rich header). 10.5's initialiser table does have the `Fix16` 0..7
  header constants once per TU, 100 times, so nearly every TU includes the Fix16 headers through one
  common header, PCH or not.
- **`Fix16_Point` is a class with its own `x`/`y`; `Fix16_Point_POD` is a separate type, not its base.**
  10.5 charges `Fix16_Point()` as one size-42 inline site at the top level. When `Fix16_Point` derived
  from `Fix16_Point_POD`, its ctor was a free size-31 site whose nested `Fix16_Point_POD()` (42) only got
  `budget / sites_left`, so big functions called it out of line (`??0Fix16_Point_POD@@QAE@XZ`), which the
  original never does. As a standalone class no point ctor is called out of line anywhere, and
  CarPhysics 0x5615D0 and Cranes 0x47E5B0 match. Some points still have no destructor in 10.5: `~Sprite`
  is a bare `jmp` and the `Char` constructor's EH numbering leaves out `field_98_velocity_vector`
  (members), `DrawElectricArc_5DE910`'s by-value parameter, the locals of CarPhysics 0x55F280/0x55F800 and
  Particle_4C 0x53B670, and `Camera::WorldToScreen_40CFC0`'s result (an inline returning a dtor class is
  never expanded); those stay `Fix16_Point_POD`. Other members can be `Fix16_Point` (the Crane points:
  `~Crane`'s EH state 4). The two types convert through inline reference conversion operators; each
  conversion is a free inline site, which is what gave `ShockPedsAroundSprite_5DF270` the original's out-of-line operator-
  in `MaxAbsDistance_42A6B0` (the implicit derived-to-base conversion was no site).
- The out-of-line calls to `atan2` (0x40ACD0) in 10.5 come from the normal budget (`Ang16` has no
  destructor); the plain `atan2_40F790()` inline gives them.

**Brace style is part of an inline's size.** VC6 charges an inline's front-end size: every `{}` pair adds
2, an `else` 2 more, a `const` on a reference parameter 1. `Fix16::Abs` is
`static Fix16 Abs(const Fix16& input) { if (input.mValue > 0) return input; return -input; }` (size 57).
Its 9.6f-identical alternatives are 56 (non-const ref), 58 (braced if), 60 (if/else) and 64 (if/else with
braces), and only 57 gives the original's cut-offs both in `MaxAbsDistance_42A6B0`
(`Ped::NotifyWeaponHit_46FF00` needs 2*52 + 2*Abs <= 219) and in `GetLength_41E260`
(`Car::ManageDrowning_43E560` needs SquareRoot cut off). `MaxAbsDistance_42A6B0` calls the 9.6f inline
`Max_41E130` (out-of-line copy 0x44E540): as a third site after the two Abs it sets their nested budget,
and small functions inline it whole. With these, the plain inline reproduces the out-of-line Negate/Max
calls in 46FF00, 4DF240, 471340, 572210 and 5A6E40, the plain GetLength works in Hud 5D0620, and
`Abs_negate_out_of_line` isn't needed in 444FC0 (with `IsTrainModel_403BA0()`). When a cut-off is off by
one unit across several functions, check the brace and const style of the inlines involved against 9.6f
with VC7 before adding a variant. Still open: the GetLength "x*x out of line, y*y inline" family
(`GetLength_out_of_line_x_squared`) needs Abs > 57.

**Size windows from the matched set.** Re-simulating every matched function with one callee's size
changed (inlsim model, all TUs) pins most of the common inlines: Fix16 binary `+`/`-` 52, unary `-` 42,
`Abs` 57 exactly, `operator*` 56..57, `Ang16(const s16&, s32)` 43..44 (`Ped::UpdateFacingAngle_461A60` and
`Char::ApplyRandomRotationJitter_54C6C0` break at 45), `Ang16::operator+` 52..58, `Normalize` exactly 67 (`ManageTrafficCarDirection_448CE0` rejects it at nested budgets 64 and 66, any size below 67 inlines it there),
`Fix16_To_Ang16_40F540` 41..51, `RotateByAngle_40F6B0` 138..146, `Fix16_Point()` 41..45, `GetLength_41E260`
159..162, `SquareRoot` 41..49. So a variant of a Fix16 operator or of the Ang16 normalizing ctor can't be
fixed by the operator's own size; look at the caller (`inlsim --scan`). The free ones were enough for one
family: `SquareRoot` is 48 (`const f64 value = input.AsDouble(); return Fix16(sqrt(value));`, a cast to
f64 or a `const` on a local counts too) and `GetLength_41E260` is 162 (nested `if/else` instead of
`else if`), both identical to 9.6f with VC7. Then the plain GetLength gives the original's out-of-line
`SquareRoot_436A70` in `Car::ApplyExplosionImpulse_443710` and `Crane::ComputeHookPolar_47F6C0`
(which reads `kZero_679E70`). A named `Fix16` local (`Fix16 r(...); return r;`) is not 9.6f-identical
(VC7 copies it to the return slot). Deleting an unused inline from `Fix16_Point.hpp` moves register
tie-breaks in six matched MapRenderer functions, so the two freed GetLength variants stay, marked unused.

**Operator sizes: an open contradiction.** The original's own decisions suggest smaller Fix16 operators
than ours (`*` 52 and `+` 47, `return Fix16(expr, 0);` with no local; body forms move sizes in steps of 5):
`GetLength_41E260` callers reject `Abs(y)` but accept the later `y*y` (562560, 5620D0, 559C30), and
`RotateByAngle_40F6B0` callers reject both multiplies but accept the `+` (5DDD20, 5E2940). With those sizes
about 15 matched functions match with plain 9.6f source (no variants) and WIP 55FA60 goes 179 -> 34. But
`Weapon::smg_5DDD20` then needs `*` > 55: its add must stay the opaque `Add_40AC50` (compiling the inline
`Fix16_Point::operator+` body earlier in the TU makes VC6 treat it as nothrow, and the later
`fire_truck_flamethrower_5E0B10` loses its EH state stores `movb $3/$2`), and with it the rotate's nested
budget lands at ~55. No single operator size set fits every match unless some callers are a few dozen
front-end units smaller than ours, which leaves no trace in the asm (brace pairs cost 2 each). So the
sizes stay as they are. `SquareRoot` is pinned to 44..46 by 442810 vs 5224E0/443710 under the smaller
operators (forms: 41 plain, 42/43 with one/two f64 casts, 46 with an f64 local, 48 with a const local).

### Inline budget: more patterns (round of 9.6f recoveries)

- **The function markers don't change code.** A build with `MATCH_FUNC`/`WIP_FUNC`/`STUB_FUNC` defined
  empty gives the same asm for every matched function and the same score for every WIP (Oct 7). Moving
  the 12 WIPs that sit out of address order in their file into address order changed none of their
  scores either. 34 files are now in address order (the other 21 need forward declarations first); that
  changed no matched function and no WIP score.
- **Check global types and addresses with `Scripts/bin_comp/check_global_inits.py`.** It reads 10.5's
  static initialisers and reports globals the original constructs dynamically that we declare as a POD,
  store widths that differ from our type, constants that differ, and initialised class globals no
  original initialiser writes. The verifier never checks which global an instruction reads, so a
  matched function can read a mislabelled global: `CarPhysics::PoolAllocate` read `kAngZero_66AC08`,
  which is an unused `Fix16(96)` of another TU; the real `Ang16` zero is 0x6FE3C0.

- **Two fire truck guns, one opaque add (`Weapon::fire_truck_gun_5E0E70`).** Both 10.5 fire truck guns keep
  the `movb $3/$2` EH stores around their `Fix16_Point` add. In one TU only the first caller of the inline
  `operator+` can keep them (see the nothrow rule above), so one of the pair calls the `EXPORT` copy
  `Add_40AC50` and the other the inline operator. That also moves a site, which the free 9.6f getters
  `IsTargetHit_41CC70()` (for `field_4`) and `Car::GetDriver_4118B0()` put back: with them the plain
  `RotateByAngle_40F6B0` gives the original's out-of-line `Negate_4086A0` in the second rotation, and the
  `*_OOL_40F6B0` variants aren't needed.
- **A getter is not a field read for register allocation.** `GetDriver_4118B0()` sits before every budgeted
  site, so it changes no inlining decision, yet it alone took 5E0E70 from 236 to 22 (every
  `eax`/`ecx`/`edx` choice in both rotations). The expanded inline body adds IL temporaries and so moves the
  register tie-breaks. When a near miss differs only in register rotation, try the 9.6f getters for the
  fields it reads (`docs/inlines_96f.md`), even ones that look as if they can't matter.

- **Declaration order picked the losers** while `Fix16_Point` derived from `Fix16_Point_POD`: the first
  declared points got their nested `Fix16_Point_POD()` ctor outlined once the budget ran out. With the
  standalone class (see "Inline calls and EH states") the ctor is a top-level site and stays inline, so
  the declaration-order workarounds (`Hud_Arrow::UpdateScreenPos_5D0850`,
  `Camera::ApplyCarVelocityCameraOffset_436200`) are gone. Turning inline getters/setters into
  plain field accesses also freed ctors (`Trailer::UpdateTrailerAlignment_407CE0`).
- **A ternary costs less than an inline function.** The same `GetLength` as a ternary freed budget;
  the same ternary wrapped in a static inline did not (5D0850). Writing `Abs_436A50`/`Multiply_408680`
  calls out by hand freed it too (`CarPhysics::ComputeEngineTorque_561970`).
- **The same `Ang16` operator can normalise out of line in one branch and inline in the next**
  (`Weapon::ChainShockTargets_5DFB60`): write both the same way and let the budget decide.
- **Unused calls past the budget stay.** An unused `PolarToCartesian_41FC20` or `x = sin * r` is
  dropped while inlined, but past the budget its `Multiply_408680` calls remain, as in the original
  (`ParticleManager::GunMuzzelFlash_53E970`).
- **Outlined ctors: one symbol per original target.** Past the budget an `Ang16` ctor becomes the COMDAT
  `??0Ang16@@...`/`?Normalize@Ang16`, which matches as long as the function doesn't also call the named
  `AssignNormalized_409300`/`Normalize_406C20` for the same original callee (see
  `Ang16::Fix16_To_Ang16_ool_40F540`). `Ang16(x, 0)` falls back to the unnamed Normalize copy the same
  way (`fire_truck_gun_5E0E70`).
- **An inline returning a `Fix16_Point` is charged but never expanded.** `Fix16_Point` has a destructor,
  so VC6 accepts such an inline (the log shows INLINE, size charged, no nested walk) and then calls its
  out-of-line copy. Many "exported" `Fix16_Point` getters are those copies of 9.6f inlines: writing the
  9.6f inline (`Object::GetSpeedVector_482C50`, copy 0x52AE90; `Object_3C::GetSpeedVector_482BA0`,
  copy 0x52ADF0) in place of the export call adds its size to the caller's charge, which is what let the
  plain `GetLength_41E260` reproduce the original's half out-of-line expansions in
  `Object::SetMovementVector_5224E0` and `Object_3C::GetMovementSpeedAndAngle_521FD0`. The same
  applies to `Fix16_Point::operator+`/`-` (0x40AC50/0x40AC80): an explicit `Add_40AC50(...)` call is not
  charged, the operator is (81).
- **`MultiplyByFix16_401CB0` explains the miss2 `Normalize_406C20` calls (almost).** The script
  rotations (`ScriptThread::SCRCMD_OBJ_DECSET_5038D0` and siblings) are 9.6f's
  `kDegreesToAng16_6F8044.MultiplyByFix16_401CB0(Fix16((u16)rot))`: its normalizing ctor is two levels
  down, so Normalize goes out of line in the bigger functions. It matches 503680, 503A20, 503FB0 and
  504420, but 5038D0, 503BC0 and 5041C0 then need about 5 more units for the ctor (simulated: the
  helper would have to be a free site, size <= 40), so they keep `ConvertAndMultiply` + explicit
  `Normalize_406C20` for now.
- **Packed `Ang16` temp slots in compares** (two 2-byte temporaries in one dword) come from
  `Ang16(a.rValue - b.rValue).Normalized_406C20()` inline, not a by-value helper (`CarAI` 44A1F0, 452060).
- **The last MaxAbsDistance variants were missing 9.6f helper calls, not a different inline.**
  `Weapon::ChainShockTargets_5DFB60` takes the plain `Fix16::MaxAbsDistance_42A6B0` at both sites once the car
  branch calls 9.6f's `Car::IsFlameproof_425770()` wrapper (one free site after both calls) and
  passes `atan2_fixed_405320` its differences as temporaries like 9.6f (named `dx`/`dy` locals were 5
  size units too many: the ped site's nested budget was 104 where its y difference needs < 104).
  `Ped::HandleShootingAtCar_46FC90` needed the 9.6f `Weapon::SetTargetHit_433810` and
  `Ped::get_car_416B60` calls after it (free sites), `Ped::TaxiCustomer_AI_460820` has
  `case no_obj_0` first in its switch (the later cases' sites leave the y difference and Abs out of
  line; the code layout doesn't change).
- **`Car::IsFlagSet_411930` is `if (...) return true; return false;`.** The `!= 0` form gives a
  `shr`/`test $1` for `!IsFlagSet(0x400)`; the if form gives the original's `testb $4,0x79(%eax)`. Both
  bodies compile to 9.6f 0x411930 with VC7.
- **10.5 inlines `Max_44E540` in small functions** (`Ped_List::FindClosestActivePed_471340`,
  `SpriteList::FindClosestSprite_5A6E40`, `PoliceCrew::CanTrackCriminal_572210` all have the compare and no call),
  so 0x44E540 is probably the out-of-line copy of 9.6f's `Max_41E130` inline (`if (a > b) return a;
  else return b;`, size 62, VC7-identical to 9.6f), which `MaxAbsDistance_42A6B0` calls. Making
  `MaxAbsDistance_42A6B0` call that inline is not consistent yet: the extra nested site leaves
  `TaxiList::GetTaxiNear_457BF0`, `Sprite::MinDistanceToAnySpriteBBoxCorner_5A22B0` and
  `SpriteList::TakeClosestSprite_5A6EA0` one unit short for their first Abs's negate (nested 41, needs
  42) unless Abs loses its `else` (size 58, also VC7-identical to 9.6f 0x403840), which then breaks
  `Car::GetCarLinearSpeed_43A240` (through `GetLength_41E260`) and needs one more site after the
  car call in `Weapon::ChainShockTargets_5DFB60`. Reusing `diff_x` for the result (size 112) fixes those three
  but gives `Ped_List::FindClosestPedInViewCone_4713C0` other stack slots. Still open.
- **`RotateByAngle_40F6B0` is the 9.6f body.** VC7 `/O2 /Ob0 /G5 /GX` compiles the plain inline to 9.6f
  0x40F6B0 exactly (62 instructions, stack offsets included), so a call site that needs a variant points
  at its caller. `DrawElectricArc_5DE910` needed 9.6f's `FromPolar_41E210` (size 73) before the loop's
  rotation. Still open: `SpawnCabAndTrailerHelper_408370` (the first rotation needs nested 52..56, i.e. 14
  sites from it; the second needs < 42, i.e. one site of 79+ between them, which no add form gives:
  `pos + hitch` is 81 but brings its temporary's dtor site) and `EmitImpactParticles_53FE40` (first rotation
  at nested 46, needs 2 more free sites after it or a caller 37..94 units smaller).

### Locals, temporaries and the shape of returns

- **One result local, one return.** `T r; ... r = X; ... return r;` gives the per-path
  `mov ret,%ecx; mov %eax,(%ecx)` epilogue and stops VC6 merging identical tails
  (`ComputeEngineTorque_561970`). `return Ang16(expr);` gives each return its own temporary slot
  (`Char::GetNextRotationToward_550F60`).
- **`T x; x = f();` is not `T x = f();`.** Assigning lets the slot be reused by later temporaries,
  shrinking the frame (561970). For `Ang16`, `result = a + b;` into an existing local inlines the
  whole operator including Normalize; initialising or returning leaves Normalize out of line (550F60).
- **Temporaries get their own slots; sibling named locals share one.** Pass `atan2` arguments as
  temporaries when the original has a slot per case (`Ped::UpdateFacingAngle_461A60`).
- **Copying a constant through a local** (`lodword = kZero; v9 = lodword;`) keeps VC6 from caching
  the global in a callee-saved register (`CalculateFrontWheelForce_561E50`).
- **Free-style vs member add.** A static `Fix16::Add_ref(a, b)` loads the left operand into the
  result register; member `operator+` loads the right one (561970).
- **`x += dx; y += dy;` order** decides whether both loads come before both stores in a `u8` pair
  update (`Car::CountConsecutiveArrowBlocks_4410D0`).
- **EH states reveal source order.** A path with lower EH state numbers comes first in the source even
  when the block layout puts it last (`ShockPedsAroundSprite_5DF270`). The EH state at entry tells how many destructible
  locals are declared at the top (`SpriteShape::UpdateRotatedBoundingBox_5A3550`).
- **A by-value `Fix16_Point` argument copied as two dwords from a temporary** means the parameter is
  `Fix16_Point_POD` (`DrawElectricArc_5DE910`).
- **`default: break;`** changes which case keeps a shared tail when cases cross-jump (461A60).
- **Expanded static inline helpers share temp slots across call sites.** The same expression written out
  at each site gets its own temporaries per site. When the original frame is bigger by about two temps
  per site, write it out: the `atan2` angle at each site gave `Char::HandlePedCollision_548BD0` the
  original's 0x4C frame (518 -> 162).
- **Assign after declaring to stop argument folding.** `T x; x = ...;` keeps VC6 from folding a single-use
  local into the call arguments and keeps left-to-right order (`Weapon::spawn_bullet_5DCF60`).
- **`x = x + y` vs a new `Fix16 v = x + y`** decides whether the value gets a callee-saved register.
- **`const T& x = a * b;` is a third option next to `T x = ...` and `T x; x = ...`.** The reference
  binds the product temporary, which VC6 allocates like a temporary: other slots, other CSE spills, and
  for `Fix16` products another `__allmul` operand order. In `ComputeCarMassAndInertia_454410` the two
  inertia products pushed their operands swapped whatever the source order; `const Fix16&` on
  `inertiaBase`, `heightXConstant`, `frontMass` and `rearMass` (found by trying all 128 value/ref
  combinations of the named locals in a small model of the function) matched it.
- **A temporary passed straight to an inline can share a slot that a named local can't.** In
  `ComputePointVelocity_561380` the `Fix16_To_Ang16` result and the angle sum passed directly into the
  rotation (`Rotate(Add(theta, Fix16_To_Ang16(w)))`) share the first rotation's sin/cos slots (cos even sits
  in the dead `point` parameter slot); as named locals they took fresh slots (116 -> 78).
- **A named class local only frees its slot when its scope closes, even if it is dead earlier.** In
  561380 the original reuses `local_pos`'s slot for the `Negate_4086A0` and `operator+` temporaries
  after the second rotation; at function scope ours kept the slot to the end. A block from `local_pos`'s
  declaration to the end of the second rotation matched (78 -> 0), with one more point at function scope
  for the entry EH state 3, and an inline-bodied `operator+` (out of line, but nothrow, see the EH notes)
  after the block so the scope end needs no EH state store. Found by brute force over scope ends and
  the number of top-level points with the fast TU compile.
- **Block-scoped address-taken locals share frame slots with dead compiler temporaries.** Moving a
  declaration between function and block scope fixes slot order and frame size (`Ped::ExitCarStateMachine_46C250`:
  the z temporaries in their own blocks). A block-scope local's slot is reused by later temporaries (a
  struct-return result) only after its scope closes, so end the scope before the call when the original puts
  the result in the dead local's slot (`Car::ApplyExplosionImpulse_443710`; the atan2 copy in
  `ApplyCarVelocityCameraOffset_436200` lets the sine temp take the dead `pCar` slot). A store to an
  otherwise unused local showed up only once a `Fix16_Point` ctor went out of line (address-taken, 436200).
- **A local initialised from an inline's return value sits in the temporaries area.** In
  `Char::GetNextRotationToward_550F60` the original's `Ang16 v12` is at 0xE, below the return temporaries
  and the `u8` locals. `Fix16 f = ...; Ang16 v12(&f, 0);` put it among the named locals (frame 4 bytes too
  big); `Ang16 v12 = word.MultiplyByFix16_401CB0_ctor_ool(vel);` (an inline whose product is its own local)
  gave the original's slot and frame (452 -> 164).
- **`obj.field = f()` with an inline reference getter on the left computes the address first.** The original
  of `sound_obj::HandleVocalStreamSwitching_57DF10` calls `GetVocalPosMs` and then indexes `RadioEmitter(i)`;
  assigning the result to a local first (`pos = f(); RadioEmitter(i).field_18 = pos;`) gives that order.
- **`&f()` on a by-value return passes the hidden return slot straight on** and fixed the frame of
  `Trailer::UpdateTrailerAlignment_407CE0` (the cab velocity passed directly).

### More from rebuilding broken WIPs

- **Case source order is visible in the binary.** The case bodies' layout and the EH state numbers of
  case temporaries both follow source order, even when the jump table doesn't
  (`Char::UpdateAnimState_546360`, `Car::HandleCarHitByObject_43F130`). Reordering the cases fixed
  most of the structural drift in both.
- **A user-defined `Fix16_Point` copy ctor costs inline budget; the implicit one doesn't.** Removing it
  matched `SpawnCabAndTrailerHelper_408370` with no other function changing.
- **Byte parameters:** a caller pushing a byte register without zero-extending means a `u8` parameter
  (`CarDoorAlignmentSolver_545AF0`).
- **`Fix16(u32)` vs `Fix16(s32)` per argument:** a plain int variable converts through 0x4926F0, a computed
  one (`x + 1`) through 0x4369F0 (`Map_0x370::IsTileBlockedForSprite_4E1E00`).
- **`x = obj.inlineWrapper();` into a declared local** keeps the variable out of memory; initialising it or
  a direct call pins it to the stack (`DrawElectricArc_5DE910`).
- **Inline `const T&` overload forwarding to a `T*` export** evaluates all arguments before pushing; the
  original pushes `&rvalue` first. Pass `&expr` to the pointer overload (43F130).
- **Two identical blocks the original keeps apart:** write them slightly differently (a local in one,
  the expression in the other), or VC6 merges them (`Ped::HandlePedHitByObject_45D000`). Changing the
  condition form (`if (a == 1 && f()) {...} return;` vs `if (a != 1 || !f()) return;`) can also stop
  cross-jumping (`Ped::MeleeAttackStateMachine_46B670`).
- **One inline, two bodies:** the original can inline a function in one caller with different nested
  inlining than its out-of-line copy (`IsPedAThreat` in 45D000 vs 0x465D00). Use a separate inline copy.
- **`mov <global>,%ecx` before a call to a "static" member** means it's `__thiscall`
  (`Map_0x370::FindNearbyBlockOfType_4E4930`).
- **`flags &= 0xF7` on a u32 where the original has `and al,0xF7`** is a bug: write `&= ~8`.
- **Two locals with the same constant:** assign the constant to each; `b = a` merges them into one
  register (`Garage::ParkCarAtDoor_534700`).
- **Identical bytes in 9.6f and 10.5** (different compilers) mean prebuilt library code, which VC6 likely
  can't reproduce (`DMA_Video_LoadDll_5EB970`).

### More from the third round of broken WIPs

- **IDA's function-scope locals cost a lot.** Declaring locals where they are used (and deleting
  IDA temporaries) moved the zero register and was most of the match in
  `Ped::RobbedDriver_AI_461630` (310 -> 50) and `SpawnPedestrianAt_46E380`.
- **`T x; x = Fix16(...)` vs `T x(...)`** for locals built from float conversions changed the register
  allocation of the whole function (`Sprite::ShowId_59EB30`, 463 -> 74). Declaring a variable at the top and
  assigning it later also kept a value in one register across a loop (`TrafficSpawner::SpawnTrafficCar_582480`,
  1805 -> 467).
- **Helpers that 9.6f writes out were not inline functions.** 9.6f (`/Ob0`) shows real calls for real
  helpers; plain code there means plain code in the source. Turning such code into inline helpers spends
  inline budget (`PoliceRoadblock::CreateRoadblock_575FF0`: removing three such helpers let Normalize
  inline again, 751 -> 529).
- **A global moved to another TU** gives 16-bit `mov`/`sub` from memory for `Ang16` constants
  (`CarAI::AlignToLaneCenter_44AF00`: kAng0/90/180/270 now live in `Car_10.cpp`).
- **Statement order picks `inc mem` vs load/inc/store.** `bFound = 1; y++;` gives load/inc/store,
  `y++; bFound = 1;` gives `incb mem`, and then lets VC6 cross-jump the tail (575FF0).
- **Tail merging between identical case tails** (575FF0, 582480): two jump-target copies merge into the
  later one; a fallthrough copy and a later jump-target copy merge into the fallthrough; a jump target and a
  later fallthrough don't merge. Blocks with the same final asm but a different statement order don't merge.
- **`u8 r = rng(); if (r < 4) r += 18; else r += 27; f(r);`** matches where the ternary argument spills
  (46E380).
- **Saved globals:** `CarAI::UpdateStateMachine_44E560` saves `gCurrCarAI_TargetX/Y` at entry and restores
  them twice; a missing restore is a logic bug that leaks offsets into the global.

### More from the fourth round

- **Early returns cost inline budget through destructors.** In an EH function with `Fix16_Point` locals,
  each early return expands their destructors; nesting with one shared `return true` brought the
  `Fix16_Point` ctors back inline (`Sprite::PointInsideRotatedBounds_5A1490`, 296 -> 60). Fix16 compares
  (`a >= -b`) cost several expansions; raw `mValue` compares are cheap.
- **Named exports inside file-local `_ool` helpers:** `t.Add_408660(x)` reaches the
  `operator+` export (0x408660), `DivideInt_53E860(2)` the divide export; otherwise the COMDAT copies are
  called, which `permuter_score.py` scores as 0 but the exe never matches.
- **Ang16 sum forms:** `Ang16(s16, u8)` gives a 16-bit add + `jns`; `operator+` (`const s16&` ctor) a 32-bit
  `lea` + `test/jge`; `Ang16(x).Normalized_406C20()` an out-of-line Normalize after a 16-bit store;
  `s16 v = ...; Ang16((Ang16&)v, 0)` a dword store and an `AssignNormalized_409300` call
  (`Weapon::shotgun_5DD290`, `Char::HandleGenericCollision_54A530`). As a file-local helper
  returning `Ang16((Ang16&)v, 0)` it matched `Weapon::fire_truck_flamethrower_5E0B10`.
- **`p.x.Multiply_408680(cos) + p.y.Multiply_408680(sin)` with an inline non-const `operator+`** loads the
  `y*sin` product first, as the original x line of out-of-budget rotations does (5E0B10).
- **0x4516B0 is a constructor** (`Ang16(Fix16*, s32)`): called out of line, its constant argument is pushed
  before a complex pointer argument is evaluated (`EmitImpactParticles_53FE40`).
- **A method call on `ecx=&param` in 9.6f** means the parameters are one by-value struct
  (`EmitImpactParticles_53FE40` takes a `Fix16_Point`).
- **A local flag can replace a goto.** A `u8` flag set on several paths and tested once is threaded into
  direct jumps (`PoliceCrew::State5_PursueOrChase_572920`). A jump that skips a test of a value already
  known false is VC6 threading, not an IDA goto (`CarAI::TrySetTargetDirectionFromArrows_447D40`).
- **An inline helper with every value as a by-value parameter** evaluates all arguments before any store,
  giving a load-all-then-store schedule (`Car::TrainUpdate_442D70`'s `SetPrism`).
- **Mixed if-chain forms decide tail merging:** some cases needed early returns, others nested
  if/else-if (447D40).
- **Function-scope temporaries shared across inline sites** (`abs_x/abs_y` for three `Fix16::Max`) fixed the
  slot order (`Ped::Threat_Reaction_AI_465270`). Reusing one `u8 i, j` pair across sequential loops did the
  same (`sound_obj::ProcessActiveQueues_41AB80`).
- **Two `memset`s of small globals** give two interleaved zero registers (`read_input_device_498DA0`).
- **A ternary pointer argument after shared pushes** can be two calls whose tails VC6 merged
  (`Ped::FindBestTargetPed_466BF0`).

### Round 8 (far-off WIPs)

- **Store order before a merge point:** `v32 -= k; v33 = 6;` instead of the reverse stopped VC6 merging the
  `v32` store with the other branch's copy and matched `CarAI::BrakeForBlockedRoadAhead_4482C0`.
- **Scalars declared before `Fix16_Point` locals** move the EH state store after their stores, and a copy
  passed by reference inside a `{}` block shares its slot by liveness: matched
  `Object::IntegrateMovementAndCollisions_523BF0`.
- **`default: break;` first in a switch** keeps a shared tail in the first identical case, and the later
  cases jump back into it (`CreateRoadblock_575FF0`, skeleton 23 -> 5). `return` instead of `break` in a
  case picks which copy of a shared tail survives (`HandlePedCollision_548BD0`).
- **Constant reuse follows IL order:** after `reg = 0` for a register local, later `char = 0` stores use
  `mov %bl,mem` instead of `movb $0`; zero the stack flags first (`PlayerScoreTracker::AwardPedKilledScore_592660`).
- **Each distinct unnamed temporary gets its own slot** (`Ang16(a - b).Normalized_406C20()`), identical ones
  share it, and a named local inside an inline helper shares one slot across all its call sites
  (`CarAI::AlignToLaneCenter_44AF00`).
- **`field += k` vs `field = field + k`** on an `Ang16` member: inline normalise on memory vs a temporary
  and an out-of-line Normalize (`Char::UpdateWalking_54DDF0`, skeleton 8 -> 0).
- **`?:` as an `if` condition** is materialised with `setcc` when its arms are compares; an inline helper
  with `if/return true/false` gives branches (`HandleGenericCollision_54A530`).
- **Swapping an if/else's arms** moves blocks (the `then` arm is laid out first) and the cross-jump
  direction (`IsThreatToSearchingPed_4661F0`, `ReactToNearbyCar_451980`).
- **Passing full member chains** to `set_xyz_lazy_420600` keeps the original's self-compare of z; a cached
  `pSprite` folds it away (`AlignToLaneCenter_44AF00`).
- **`wsprintfA` (import, `call *%esi`) vs `sprintf` (static CRT)** shows only in the call form
  (`Start_NetworkGame_5E5A30`).
- **A by-value result local in an inline helper** (`Fix16 result; result = Max_44E540(...); return result;`)
  gives the original's `mov (%eax),%reg` copy of the out-of-line result; `return Max_44E540(...)` builds it
  in a stack slot instead. Past the inline budget, one helper per call site with the Abs variant each site
  shows (both `Abs_436A50`, mixed, or a `__forceinline` Abs with `Negate_4086A0` out of line) matched
  `Explosion::ApplyBlastDamage_541850`, together with the next two points.
- **Branch order decides slot sharing.** `if ((t > 50 && t < 60) || (t > 80 && t < 90)) {A} else if (t == 99) {B}`
  (the 9.6f order) let A's locals share slots with B's; the inverted `if (!(...)) { if (t == 99) B } else A`
  gave A its own slots (frame +16, 541850).
- **No CSE local for a repeated product.** `x - f * k`, `x + f * k`, ... written out on each line (9.6f
  recomputes it) gave the original's register order; a named `v4 = f * k` rotated the registers (541850).
- **Member vs free helper for an out-of-line `Ang16` add.** `a.Add_ool(b)` (`s16 value = rValue + rhs.rValue;
  return Ang16(&value, 0);`, new in ang16.hpp) gave the original's slot order and load order; the same body as a
  static `AddAng16_ool(a, b)` swapped both. `(k + d) + Fix16_To_Ang16(...)` with the right operand unnamed gives
  that operand (computed first) the lower slot; named, it gets the higher one. Matched
  `Explosion::EmitBuildingDebris_22_23_24_25_542E30` with a file-local `PolarToCartesian` that calls both multiplies out of line.
- **`(a - b).mValue >> 14` instead of `(a - b).ToInt()`** saves one inline expansion per site with the same code
  (`Map_0x370::AdvanceAlongRailwayChecked_4E7190`: four of them paid for the `KeepDir` inline that keeps `xor; test` unfolded).
- **`??1Fix16_Point` in an object's relocations can be just the EH unwind funclet** placed after the function,
  not a call in the body (IsProbePathClear_4E5640). The outlined `Fix16_Point_POD()` that IsProbePathClear_4E5640 had was the nested
  base ctor of the old derived `Fix16_Point` (480 -> 275 with the standalone class).
- **The shared EH epilogue** (`TickObject_5283C0`, `HandleCarImpact_5538A0`, `Start_NetworkGame_5E5A30`) and
  the shared `return 0` tail (`Ped::SetObjective2_463830`) are still not reproducible: VC6 copies the tail into
  each predecessor. A small test file kept copying across every source form tried, except an `int` callee
  parameter or `/Os`. `FindBestTargetPed_466BF0` matched once the shared block was the right copy (next item).
- **Which `return 0` keeps the shared block.** With several `return 0;` the kept `xor eax,eax` block is the one at
  the first `return 0` in source order, unless a later copy is a fall-through block: `switch {...} return 0;` puts
  the trailing return right after the dispatch (`dec; je CASE; [ret 0]`) and that copy wins. Fold early returns
  into one `&&` condition to make the wanted one first, and guard the switch (`if (p) { switch ... } return 0;`)
  so the trailing return is a `jmp` after the cases; then dupB also moves the epilogue into the kept block, which
  a `return pBestPed` shares (`FindBestTargetPed_466BF0`).
- **Then-arm or else-arm decides which duplicate block survives.** Two identical blocks in different cases
  (`BusCustomer_AI_461290`, case 38 and 34 both leave the bus): with both as then-arms the earlier copy was kept,
  with the case 34 copy as the then-arm of an if/else and case 38's as a then-arm too, case 38's became the
  jump. Writing the block only once with a goto kept the layout but lost the register allocation of the duplicate.
- **Per-arm stores of a returned field are fine when the return tail is over 20 bytes.** `ComputeAimAngle_45C9D0`
  stores `field_130` in both arms and jumps to the 21-byte tail (SIB bytes counted, see the `Marker_<addr>_fpo`
  note); an earlier "VC6 copies the tail" observation came from before that fix.
- **A reload from the argument slot means the parameter is used.** `mov 0x18(%esp),%al` after a `push ecx` + 4
  saves prologue is the first argument, not a spilled local; `HandleVocalStreamSwitching_57DF10`'s "unused"
  parameter is the speed-doubling flag tested before every `SetVocalSpeed`.

### Inlined Ang16 operators on globals (`CarAI::AlignToLaneCenter_44AF00`)

- **A global used as `this` in one inlined member call and as the reference argument in another loads as
  32 bits.** With `kAng180 - d` and `d + kAng180` (both `Ang16` member operators, inlined) VC6 emitted
  `mov kAng180,%edx; mov d,%ebx; sub %ebx,%edx` (and sometimes hoisted both loads above the branch) where the
  original has `mov kAng180,%dx; sub d,%dx`. Each form alone, or `a.Sub(b)` and `a.Add(b)` with the same
  global on the same side, gives the 16-bit `mov`/`sub mem`. So write every sum with the same global as the
  left operand: `kAng180 + d`, not `d + kAng180`. A free or static helper taking two `const Ang16&` is always
  16-bit; so is the top-level `Ang16(a.rValue - b.rValue)`. Tested in a small file with a copy of the class.
- **Commutative operand order follows value numbering, not the source.** In an inlined `a + b` the operand
  numbered *later* is loaded first (`mov`) and the other is the memory operand of `add`. Numbering is first
  use in IL order, and for an inline call `this` comes before the arguments, which are evaluated right to left.
  So after `kAng180 - d`, `kAng180 + d` gives the original's `mov d,%dx; add kAng180,%dx`, and after an
  earlier use of `d`, `kAng90 + d` gives `mov kAng90; add d`. A free `Sub(kAng180, d)` numbers `d` first
  (right-to-left arguments) and flips the later adds. A top-level `Ang16(a.rValue + b.rValue)` keeps source order.
- **Commutative operand order is a sort on the symbols' per-function numbers.** C2 sorts each commutative operand
  list (0x1070A16E, comparator 0x1070A298) by a key from 0x10708766: `[sym+0x1C] << 5` (compiler temps:
  `<< 6`), bit 16 for non-constants, larger key first. User locals and front-end temporaries are numbered 1..0x1F
  in order of first reference in the FE IL, globals 0x20.. by first reference, and locals that don't fit into
  1..0x1F overflow to 0xA0+ (inline expansion locals 0x1A0+). So a global usually goes first against a local, unless
  more than 0x1F locals/temps were referenced before that local. `CarManager::SpawnCarOnRoadNetwork_4458B0` matched by
  writing the earlier steps in the 9.6f shape `x = x + one` instead of `x += one`: each keeps an operator return
  temporary (same code), which pushed `ground_z` past 0x1F and gave `lea (ground_z, one)`. Single-use named locals
  are forwarded by the FE before numbering and don't count.
- **Head-merging the same store above a branch needs a declaration without an initialiser.**
  `u8 bEdge; ... if (c) { bEdge = 0; ... } else { bEdge = 0; ... }` gives the original's single
  `movb $0` before the `jne` (FlowOpts merges the two identical stores of one symbol), and because its
  first reference is then after a dead parameter's last read, `bEdge` takes that parameter's stack slot.
  `u8 bEdge = 0;` at the top, or a declaration in each arm, does neither
  (`PoliceRoadblock::CreateRoadblock_575FF0`).
- **One `Fix16 x_off; Fix16 y_off;` per switch instead of one per case** removed 12 free `Fix16()` sites
  (and their size): the nested budgets of the operator sites rose just enough to inline the normalizing
  ctor while its Normalize stays out of line (13 out-of-line / 2 inline, 6 out-of-line products, all eight
  rotations written as `PolarToCartesian_41FC20`), which matched AlignToLaneCenter_44AF00. Free sites after a site lower its `budget / sites_left` share, so moving
  declarations out of repeated cases is a natural way to shift a cut-off.

### Bit clears on byte flag fields (`Ped::Reset_45AFC0`)

- **VC6 shares one mask register between a 32-bit and an 8-bit `and` with the same low byte.** In
  `Ped::Reset_45AFC0`, `field_21C_bf.b4 = 0` (mask `0xFFFFFFEF`) and `field_224 &= ~0x10` on the `char`
  field (`and $0xEF,%al`) became one `mov $0xFFFFFFEF,%eax` kept live across twenty stores, which rotated
  the register of every later read-modify-write (96 lines). `0xEF`, `0xEFu`, `& ~0x10` and the 32-bit
  forms of the `21C` clear all share it. A byte bit field (`CompilerBitField8` in `BitSet32.hpp`, as a union
  with `field_224`, written `field_224_bf.b4 = 0`) keeps its own immediate, and with the stores in the
  asm's order the function matched. So when a straight run of bit clears has its registers rotated, look for
  a constant VC6 keeps in a register for two clears and give the byte field a byte bit field.
- **`flags &= 0x7F` on a `u32` flags word clears bits 8..31 too.** The original's load / `and $0x7F,%al` /
  store is a bit field clear of bit 7 (`Char::UpdateFleeOrRunning_5504F0`: `field_58_flags_bf.b7 = 0`).
- **`flags ^= (flags ^ v) & 1` (the bit field assign idiom) without a `(u8)` cast on the field** gave back
  the original's zero register in `ebp` in `UpdateFleeOrRunning_5504F0` (304 -> 260), although VC6 then folds it to
  `and $1` / `and $~1` / `xor` where the original keeps `xor; and; xor` on an `int` flag. An `s32` flag gives
  the original's three instructions but loses `ebp` again (318), as does `field_58_flags_bf.b0 = v` (262).

### Member operator arguments and shared result locals (`sound_obj` pass, agent/fresh3)

- **The reference argument of an inlined member operator is evaluated before a `this` that is a call.** In
  `pCar->GetCarLinearSpeed_43A240() / gCarInfo_48->field_28`, VC6 computes `lea 0x28(%ecx)` for the
  `const Fix16&` divisor before the call and keeps it in a callee-saved register across it (probe: the same
  with a reference getter, a by-value getter loads the value before the call, and a named `this`
  evaluates the divisor's `cltd` before the shift). The original of `Type_10_HandleCarSkidSound_418940`
  derefs the result, shifts, and only then reloads `gCarInfo_48` and its field: that order only came from
  the raw expression `Fix16((s32)(((__int64)call().mValue << 14) / g->field.mValue), 0)`. VC7 (9.6f)
  binds the reference early too, so a 9.6f check can't tell the forms apart.
- **A result local assigned in every branch and stored once after the if/else can rotate every
  callee-saved register.** `s32 new_rate; if (..) new_rate = A; else new_rate = B; a2->field_20 = new_rate;`
  gave a2 ebx, pPhysics edi and a late `push esi`; storing `a2->field_20_rate = ...` in each branch gave the
  original's esi/ebx/edi, and with it the rear skid load into the dying pPhysics register (`mov
  0x88(%ebx),%ebx; mov %ebx,%eax; sub`). Found by the permuter after `>= 1` on the `u8` test had shown that
  the allocation could flip (418940, 108 -> 0).
- **The zero register can hinge on an unrelated store pair.** `HandleCarDoorSounds_4182E0`'s original holds
  0 in ebx for ~17 byte and dword uses; ours used immediates everywhere until the close block's
  `if (b) field_1C = 3; else field_1C = 5;` was written through a local (`s32 mod = 5; if (b) mod = 3;
  field_1C = mod;`) or a ternary (286 -> 138/154), with no other change. Declaration order of the flags,
  `char_type` flags, `== 0` compares, written-out door inlines and an inline helper for the store pair
  changed nothing. The if/else form is what the original has there, so the real trigger is still open.

### Rebuild against 9.6f with VC7 first, then fix VC6 registers (near-miss pass 2)

- **Get `sc7.sh` (VC7 against 9.6f) down before working on VC6 registers.** With `/Ob0` every inline is a
  call in 9.6f, so the VC7 score shows statement order, helper calls, shared locals and temporaries
  directly. Three far WIPs matched this way: once VC7 was near 0, either the VC6 score was already 0
  (`PoliceCrew::TryDespawnInCarCrew_571A30`, `RouteFinder::ShowJunctionIds_588620`) or the permuter found the last
  register tweak in about 100 compiles (`Ped::TaxiCustomer_AI_460820`). Before, the VC6 permuter alone had
  run for thousands of compiles without progress. `/tmp`-style helper: score each variant with both
  `sc.sh` and `sc7.sh`.
- **A local read in two branches lets VC6 hoist the shared call above the branch.** `Car* pCar =
  field_10->field_0_car;` before `if (pGroup) { pCar->Get_F76() ... } else if (pCar->Get_F76() > 80)` made
  both compilers compute `Get_F76` before the test; 9.6f loads the car in each branch. With the load moved
  into each branch, the shared `state = 5; field_2C = 1` tail also merged as in the original
  (`TryDespawnInCarCrew_571A30`, 129 -> 0).
- **A 9.6f out-pointer helper.** `Camera::WorldToScreen_40CFC0` in 9.6f writes through two out
  pointers; a by-value `Fix16_Point_POD` return gave the wrong order of the out-of-line operator calls.
  With the out pointers and `Fix16(pJunction->field_C_min_x)` written at each use (no `u8 x` locals,
  9.6f converts again after `FindGroundZ`), `ShowJunctionIds_588620` matched (136 -> 0).
- **VC6 and VC7 can want different forms; VC6 decides.** In `TaxiCustomer_AI_460820` 9.6f copies
  `(dx > dy) ? dx : dy` into a temporary before comparing it with `kFpTwo`, but a named VC6 copy
  (`Fix16 max_d = ...`, a cast, or assigning it to `dx`/`dy`) swaps `eax`/`ecx` in every later compare of
  the function. The ternary written inside the condition is what VC6 needs.
- **A reload stub at the end comes from two copies of the same tail.** The original's
  `mov 0x150(%esi),%ecx; jmp` after the abort code (other paths enter the abort with `ecx` already
  loaded) came from `if (max > two || bit) { field_150->ResumeAIDriving_43AF40(); ...; return; }` followed by
  `Car* pCar = field_150; if (empty && !despawning) break; pCar->ResumeAIDriving_43AF40(); ...` with the abort
  written twice. One shared abort block in any if/else polarity gave the stub in front of the abort.
- **9.6f is an older build; arithmetic can differ.** In `Garage::ParkCarAtDoor_534700` 9.6f computes
  `Fix16(y) - (d + w1)` while 10.5 has two `sub`s (`Fix16(y) - d - w1`). The rest of the 9.6f
  rebuild (store order, `IsLongerThanOneBlock_447ED0` as a call, no point locals) brought VC7 from 575 to 0
  without changing VC6.
- **Header inlines read per-TU constant copies.** 10.5 reads `0x6FD124` (Garage) for
  `IsLongerThanOneBlock_447ED0` and `0x706EB8` (Weapon) for `Fix16_Point::IsNull_420360`; a file-local
  copy of the inline, or `FIX16_POINT_ZERO` in the header, keeps the 9.6f call structure.
- **A store repeated in both arms of an `if` can be what the original wrote.** VC6 doesn't merge two
  identical trailing stores (`ped->field_21C_bf.b22 = true;` in each arm of `if (grenade) reload = 4; else
  reload = 50;`), and the extra constant use changes register choice for the whole function: in
  `Weapon::throwable_5DDFC0` it moved the constant 1 into `bl` as in the original (141 -> 0).
- **The case order of a second switch shows in the layout.** `PlayerScoreTracker::AwardPedKilledScore_592660` places the
  `field_290` cases 9..20 right after the dispatch: writing that case first in the switch took the
  function from 269 to 178 (`sc.sh`).

### CarAI / Orca / Draw pass (9.6f first, then VC6's registers and budget)

- **An else-if chain with an explicit null arm moves the zero register's start.** `CarAI::CheckRoadAhead_448770` tests
  three block pointers for null; the original has `xor ebx,ebx; cmp ebx,edi` right after the third `get_block`
  and `test` for the first two. Nested `if (!a) {...} else { if (f(a)) ...; if (b && f(b)) ... else ... }` and the
  `goto`/early-return forms all put the `xor` at the later `cmp ebx,eax` (38). One flat chain, `if (!a) ... else
  if (f(a)) ... else if (!b) ... else if (f(b)) ... else ...`, with `field_44 = 0` written three times, starts
  the zero register at the third null test as the original (0). Same IL for the tests; the chain changes where
  VC6 CSEs the constant.
- **A `T x; x = f();` local can change the inline budget more than the registers.** `DrawFigure_5D7EC0`'s 9.6f
  copy assigns `v12`/`v13` after the declaration (it copies the multiply result out of the return temp). That
  form fixes the register roles at the top but adds front-end size, so `RotateByAngle_40F6B0`'s nested
  `Negate_4086A0` moved to the wrong rotations (540). `inlsim.py --scan` gives the size range with the
  original's out-of-line counts; inside it, the distribution still depended on +2 size units (`u32 flags`
  instead of `s32`). Shrinking the caller to get there: a ternary for the flags (about -6) and field reads
  instead of `s32 width/height` locals.
- **Where an x87 no-op sits matters, not only how many.** In `ProjectVert_4EB940`'s last window the epilogue
  pops are interleaved with the y line's x87 chain. Two paren no-ops before `fmulp` (the conversions) leave
  `pop ebx` a free cycle before `fmuls 8(%ecx)`; writing the product as `(A * B) * (pVert->z)` puts one no-op
  after `fmulp` instead, which blocks the pop for a cycle and gives the original order (4 -> 0). 256 forms of
  the two conversions alone (0-4 parens, with or without an f32 local) never moved it. `sched.sh -r` shows the
  cycle each node is issued in; look for the free cycle the stray integer instruction takes.
- **One x87 no-op per vertex store.** `DrawTexture_5D8470`/`DrawFigure_5D7EC0` write
  `verts[i].x = ((x_pos + point.x).ToFloat());` (double parentheses), one no-op node per conversion. Without them
  regsearch reports 2 nodes short per window; with them the windows break where the original's do (78 -> 8,
  and part of DrawFigure's match). An `f32` local per store gives the same node count.
- **An x87 instruction is not issued in a cycle where a much higher-priority node is one cycle from ready.**
  The field_60 `fmuls` before the next vertex's `idiv` (`DrawGradientSlopeSouthwards_4F1660`, `Eastwards_4F33B0`):
  with the `idiv` (p ~110) ready next cycle, ours issued `fmuls`/its no-op (p 84-86) first, the original waited
  (p 66 at the same spot). Converting field_60 first and both y operands through two `f32` locals
  (`f32 f = v.mValue; f32 g = f / 16384.0f; return g;`, `(K(field_60) * K(ypos)) * (pVert->z)`) lowers it, but
  only at the vertex right before an `idiv` vertex; elsewhere it moves other loads. So those vertices use their
  own projector (`VertProjector4`); both functions match. `DrawTexture_5D8470` likewise matched with an `f32`
  local conversion on vertex 1's x only. Search per call site, not per inline.
- **The order of two `++field` statements decides a late `push ebp`.** In `AddGridCell_554710`,
  `++field_8_pNode; ++field_C_node_count;` lets the pointer increment use esi, so ebp is used only inside the
  distance branch and VC6 pushes it there (the original's late push); the other order used ebp for the
  increment and pushed it at the top (42 -> 22). `v7 = sum; v7 *= v12;` as two statements then keeps the
  product in the sum's register (-> 8).
- **Both compilers evaluate the terms of `dx*dx + dy*dy` in the same canonical order whatever the source
  order**, and the original (both compilers) has the other one. Casts, parentheses, a one-statement temp for
  one square and `v12 *` on either side do not change it; a `u16 dx` temp for one difference does flip the
  evaluation but mirrors the copy/in-place squaring (`AddGridCell_554710`, 8 lines left).

### Global register allocation: priority order, then the register order

Reversed from C2 (`Scripts/regalloc/README.md`, which also has a logging C2.DLL). Values that live
across blocks get their registers in VC6's colour pass, one live range at a time, highest priority
first. Each one takes the allowed register with the lowest score, scanning
**eax, ecx, edx, esi, edi, ebx, ebp**, and the first one wins a tie. The score is 0, minus the value's
own register preferences, plus those of the live ranges it interferes with.

So when two locals swap registers, compare their priorities. Live ranges of equal priority are
coloured in tie-break order, and in a loop that follows the order of the statements that update them:
in `for (...) { a += p[i]; b ^= p[i] * 3; c |= p[i]; }` a gets edx, b esi, c edi, and with the
statements reversed c gets edx and a edi. Reordering independent statements in a loop body is
therefore a direct way to rotate registers among equally weighted variables.
`Scripts/regalloc/ralog.sh` prints each function's decisions.

**Expression temps rotate through eax, ecx, edx.** Temps the colour pass doesn't handle get, in code
generation order, their copy-hint register if free, else the next free one of eax, ecx, edx after a
per-function round-robin cursor (then the first free callee-saved register). The cursor is not reset
per block, so a rotation that is off in one block (`eax, ecx, edx` vs ours `ecx, edx, eax`) means a
different number of picks before it, or a different block order, not a different expression in that block.

**When a constant gets a register** (measured Oct 7 with `priolog.py`). A constant used at least twice gets a
colour-pass live range of its own (kind `0x100D`): each use saves 1, its weight is the uses (times 2 per loop
level) minus 1 for the `mov reg, imm`. It is coloured like any other value, by priority. In a caller-saved
register (eax, ecx, edx: no call between its uses) it is then kept from 2 uses on. In a callee-saved register
(ebx, esi, edi, ebp: a call between uses) the local-allocation pass `0x10723B05` puts the immediates back unless
the weight is at least 3, so 4 uses in one block, or 3 that reach across blocks. That is why
`Particle_4C::PoolUpdate_53D260` needed 4 more byte stores of 1 before the original's `mov $1,%bl` appeared. Byte
and dword constants follow the same counts. Folded forms (`x -= 1`, `>= 1`, `true`) aren't uses.

| Probe (byte stores `b[i] = 1`) | Result |
|---|---|
| 2 stores, no call | `mov al,1` |
| 2 or 3 stores with calls between | immediates |
| 4 stores with calls between | `push ebx; mov bl,1` |
| 1 store before an if/else, 1 after | immediates |
| 1 store before, 2 after | `mov bl,1` |

**Which values are round-robin temps** (reversed Oct 7, `Scripts/regalloc/README.md`, "Which values get colour
live ranges"). Every expression intermediate is one pick. So is each load of a parameter or global that didn't get
a live range (it is reloaded into a fresh temp at each use). A local whose definition and all uses are in one block
is turned into expression temps before allocation (`int rot = o->f4->ang; g = rot;` is the same as
`g = o->f4->ang;`). A local that reaches another block, and a compiler temp made for a value that is used twice
(`i * 0x30` becomes `t = i; lea (t,t,2)`), are colour-pass values and don't move the cursor. To shift a rotation
by one, add or remove an intermediate before it, or make a single-block local reach a second block (or the
reverse).

A by-value `Fix16(raw, 0)` argument built from an `s32` field costs one pick even though the emitted code is the
same `mov field,%ecx; push %ecx` as a plain copy. `sound_obj::ProcessActiveQueues_41AB80` matched by passing
`reinterpret_cast<Fix16&>(sample.field_3C_speed_multiplier)` instead: the asm of that block is unchanged, but the
`AdjustPlaybackRate` rate load after it moves from eax to edx, and so do the registers in the rest of the loop.

**A `xor`/`test` that the direct form threads away: look for a compound condition, not a temp.** In
`Map_0x370::AdvanceAlongRailwayChecked_4E7190` the original keeps `mov %eax,%ebp; cmp $3,%ebp; je J; xor %ebp,%ebp; J: test %ebp,%ebp`.
`v = Get(); if (v != 3) v = 0; if (!v)` lets VC6 thread both paths and drop the `xor`/`test`; a temp
(`d = Get(); if (d != 3) d = 0; v = d;`) keeps them but `d` takes eax (`Scripts/regalloc/README.md`,
"Preferences": a call result's eax preference is re-added at every priority pass, the copy's register once).
The original tests `if (!pBlock || !v)` after `if (pBlock) { v = Get(pBlock); if (v != 3) v = 0; }`: the extra
`!pBlock` term stops the threading, and VC7 compiles the same source to 9.6f's
`cmp $3,%ebp; jne; test %ebp,%ebp; jne`, which none of the other forms gives.

A byte compare against the zero register (`cmp %bl,%al`) where ours has `test %al,%al` means the original compared
a symbol, not a call result. Assigning the call result to a local that reaches another block
(`u8 bFound = 0; if (CanAllocate()) bFound = Find(); if (bFound)`) gives the `cmp`
(`Ped::GotoAreaByAnyMeans_469060`). There it also raises the zero constant's colour priority above the switch
index, which moves the rest of the function (290), so that function is still WIP.

### Late `push` of callee-saved registers (shrink-wrapping)

VC6 doesn't always save esi/edi/ebx/ebp at entry. The prologue pass (`0x10724460` -> `0x10724A58`, reversed Oct 7)
computes, per block, which callee-saved registers it uses, and moves each register's `push` down to the first block
from which every path uses that register, and its `pop` to the last block of that region. It doesn't split edges,
so this only works when every exit from the code that uses the register passes through one block before it
reaches code that runs on the path without the save. Otherwise the push stays at entry. Probes
(`void h(int)`, a loop `for (N* q = p; q; q = q->next) h(q->d);` that needs esi):

| Source | `push esi` |
|--------|-----------|
| `if (!k) return; loop;` | at entry: the loop's exits and the early return meet in the shared return block |
| `if (!k) return; loop; g = 2;` | after the `je`: every path out of the loop passes through `g = 2` |
| `if (k) { loop; return 1; } return g2 + k;` | after the `je` |
| `if (k) { loop; } g1 = 1;` | at entry |
| `if (k) { loop; g3 = 2; } g1 = 1;` | after the `je`, pop after the (duplicated) `g1 = 1` |
| `g1 = 1; if (k) g2 = 2; loop; g3 = 3;` | after the if, before the loop |
| `if (k) { loop1; return 1; } loop2; return 2;` | at entry: both arms use esi |
| `if (!p) return; loop over p` | at entry: `p` is already in esi for the test |

So for a late push in the original:

- The register must not be used before the branch. A variable tested in the entry block and used later lives in
  its register from the test on, so test something else: the field or global instead of the local copy
  (`Hud_Brief::ClearAllBriefsWithPriority_5D4890`), or test the global and make the copy inside the `if`
  (the inlined deletes in `CarManager::~CarManager` 0x446DC0 and `SpriteTree::~SpriteTree` 0x5C5F10).
- The region that uses the register needs a single exit block: a statement after the loop inside the branch, or a
  separate `return value;` per path. Ending the branch with the loop itself, or a bare `return;` that shares the
  epilogue, keeps the push at entry.
- Which register a value gets can decide it too: in `AddGridCell_554710` the statement order put
  the increment in esi, so ebp was used only inside the distance branch and was pushed there.

## Inline asm

**16-bit `pushaw`/`popaw`.** The inline assembler can't spell them. Put `_emit 0x66` before
`pushad`/`popad`: the compiler still sees `pushad` and saves `ebx`/`esi`/`edi` as the original
does (`get_rdtsc_5BEE90`). Emitting the whole instruction as bytes loses those saves.


## Still unexplained

These came up more than once and nothing tried so far reproduces them. Notes on what was
tried are in the WIP status report.

- Identical code merged across `switch` cases, with one case jumping into another's block (`push $2; jmp`)
  where ours duplicates it (`Map_0x370` 0x4E5E90). **Mechanism known** (see "Cross-jumping keeps the copy whose jump
  was generated last"); the source form isn't. For 0x4E6190, a mixed form (cases 1/2 assign a result variable,
  3/4 `return`) gives every cross-jump of the original but returns `r = 0` with `xor %eax,%eax` (2 lines off).
- x87/integer interleaving around the inlined vertex helpers (`ProjectVertTop_46BD40`, `ProjectVertBottom_46BDF0`,
  `ProjectVert_46BC70`) in the `MapRenderer::Draw*` functions. **The mechanism is known; the source change
  is not.** The cause is the scheduler's window breaks (see "x87 code: the scheduler works in 81-node
  windows"). It is not alias precision or an escaped stack slot, as earlier notes here assumed. The original
  had about 9-11 more no-op nodes (parentheses, `(f32)` casts, `f32` locals) per window than our source, so
  its windows end earlier.
  - Example: the centre load and the dead zero high dword of the u32 -> float temp
    (`mov 0x74(%eax),%edx; mov %esi,0x1C(%esp)`) fall into the next window. They wait until after
    `fstps x; fildl y; fmuls; fmul`.
  - This also explains why the same inlined Top stores that dword early at one site and late at another.

  The table shows the effect of a patched window limit (`Scripts/x87_sched/regsearch.py`), with the source
  unchanged:

  | Function | Diff lines, stock limit 80 -> best | Limit |
  |---|---|---|
  | `draw_left_4F3C00`, `draw_right_4F4250`, `draw_top_4F4600`, `draw_bottom_4F49B0` | 8 -> 0 | 71 |
  | `Draw3SidedDiagonalUpRight_4EEE60`, `Draw4SidedDiagonalUpLeft_4EF880` | 18 -> 0 | 69 |
  | `draw_lid_4EE130` | 24 -> 0 | 69/70 per window |
  | `DrawDiagonalUpLeftFace_4EC450`, `DrawDiagonalDownRightFace_4ECE40` | 13 -> 2 | 69 |
  | `Draw3SidedDiagonalDownRight_4EF520`, `Draw4SidedDiagonalDownLeft_4EFDB0` | 20 -> 2 | |
  | `DrawDiagonalUpRightFace_4EC7A0`, `DrawDiagonalDownLeftFace_4ECAF0` | 18 -> 4 | |
  | `Draw3SidedDiagonalUpLeft_4EEAF0` | 20 -> 4 | |
  | `Draw4SidedDiagonalUpRight_4EFB20` | 22 -> 4 | |
  | `ProjectVert_4EB940` | 11 -> 4 | |
  | `Draw3SidedDiagonalDownLeft_4EF1C0` | 24 -> 6 | |
  | `Draw4SidedDiagonalDownRight_4F0030` | 22 -> 6 | |

  One limit of 69 for the whole TU takes the MapRenderer WIPs from 1246 to 983 differing lines, but it
  changes the matched `set_shading_lev_4E9DB0`. So the extra nodes are in the cluster's helpers or call
  sites, not in every function.

  **Solved for the cluster** (all functions in the table except `ProjectVert_4EB940` now match):
  - The non-side draw functions inline a second copy of the Top/Bottom helpers (`VertProjector2`) whose
    extra parentheses add the missing no-op nodes. The four `Draw*Side` functions keep the original bodies,
    which their out-of-line copies `4EAE00`/`4EAEA0` need.
  - Position matters as well as count: the y lines convert through a free inline
    (`Fix16ToF32_Rounded`, an `f32` local) so the rounding node sits between `fildl` and `fmuls`.
  - The side family's `ProjectVert_46BC70` converts `field_60` through a double-paren free inline, so that
    subtree is heavier and is evaluated first.
  - Both must be free inlines (size <= 40): the same code in the helper body grows Top/Bottom past the
    inline budget of functions that end at exactly 0 (`draw_left_4F3C00`, `DrawLeftSide_4EA390`).
  Count the nodes with `sched.sh` and check the whole TU with `regsearch.py --tu`.

  What earlier attempts ruled out (about 600 compiles):
  - **The compiler build.** decomp.me's VC6 RTM, SP3, SP4 (byte-identical to ours), SP5 and SP6 give the
    same code, and the 10.5 Rich header matches our objects (Utc12_CPP 8799/8797, Linker600 8447).
  - **Changes with no effect:**
    - about 40 per-file flag combinations;
    - float vs double forms of the centre conversion;
    - operand order;
    - about 200 helper variants: local camera pointer, local scale, by-value or by-ref params, member vs
      free helpers, `__forceinline`;
    - alias markers: extern or volatile globals, address-taken slots.
  - **Helper forms that help other MapRenderer functions but not the cluster** (scored over all 30 WIPs):
    - `pVert->y = (f32)(y * scale) + c`, or an `f32` local for the y product: -79 to -88 lines in total,
      but 7 functions get worse;
    - a local `Camera*`: -94 lines.

    Under the window rule, these change the node count in the wrong places. See `docs/x87_handoff.md`.
- Inline bodies for 25 other `Fix16`/`Fix16_Point` operators (`operator/`, `Multiply_438FE0`, `Divide_442CB0`,
  `Negate`, `Max`, `Abs`, ...), like the one that helps `Fix16_Point::operator-` (`Sub_40AC80`): no new matches,
  and most broke existing ones (`Negate_4086A0` -32, `Multiply_408680` -26).
- A compare scheduled before a volatile load instead of after it (`cmp $0xF,%al` in
  `sound_obj::ProcessPoliceRadioWordsPlayback_427220`).
- A store scheduled before the `lea` of an out pointer rather than after it
  (`sound_obj::InterrogateAudioEntities_41A730`). In `TrafficSpawner::GetRandomTrafficSpeed_583750` it went away
  once each branch only set lo, hi and the random factor and one shared `*pRet = lo + t*(hi-lo)` ended the
  function; the final sum is still in `ecx` instead of `eax` there.
- A `switch` that clobbers its value (`add $-39,%eax`) and reloads the parameter for
  `default`, where ours uses `lea` into another register (`Object::GetExplosionTypeForItemDefinition_526830`).
  Also `NetUi::SetGameSpeedTextLabelAndSlider_51CFC0`. There each case also repeats the whole
  `SetDlgItemTextA` call where we share one tail. 200 permuter compiles found nothing.
- An `s16` parameter returned with a 32-bit `mov` in `default` (`gtx_0x106C::GetSpriteTrueIndex_5AA460`).
- Global load register choice in a run of similar statements (`Camera::UpdateBoundaries_435B90`).
- A dead parameter slot given to a different local. In `CarManager::SpawnCarOnRoadNetwork_4458B0`
  the original puts an unused `u8` out byte in `xpos`'s slot and the y integer in `ypos`'s.
  Ours gives `found_z` the `xpos` slot, which shifts the frame (0x34 vs 0x30). Declaration
  order, passing `(u8*)&xpos` and the permuter didn't help.
- In `sound_obj::ProcessEffectOnlyObject_41E850` the original copies the sample index into `eax`
  for `GetPlayBackRateIdx` (`mov %edi,%eax; push %eax`) and reloads `field_14` for
  `RandomDisplacement`. Every spelling we tried either pushes `edi` directly or swaps the call
  order.
- Error blocks that cross-jump into each other's identical `ret` tail
  (`DMA_Video_LoadDll_5EB970`: the `load_gbh_func` failure blocks). With `/O2` our VC6 keeps
  every block separate. No compiler flag reproduces it:
  - `/O1`, `/Os` and `/Ogs` add an ebp frame and merge every block into one path.
  - The `/O2` variants change nothing (`/Ox`, `/Oy-`, `/Gy`, `/Gf`, `/GX-`, `/Ob0`, `/Zi`, `/Z7`).
  - A debug or edit-and-continue build is ruled out: the target has no frame pointer and keeps
    values in registers, and VC6 rejects `/O2` with `/ZI` (D2016).

  It comes from a prebuilt DMA library built with another compiler (the 8830 compiler of the Rich header; the
  level editor's copy of the loader is a VC5 build), so it stays `WIP_FUNC`. See "A merged-into cross-jump
  target accepts one-instruction matches" and `docs/match_attempts.md`.
- (Explained) The empty `Fix16_Point_POD()` default ctor called out of line
  (`??0Fix16_Point_POD@@QAE@XZ`) for points declared at the top of big functions came from
  `Fix16_Point` deriving from `Fix16_Point_POD`: the base ctor was a nested site that only got
  `budget / sites_left`. `Fix16_Point` now has its own `x`/`y` (see "Inline calls and EH states")
  and no point ctor goes out of line any more, as in the original.

**A 9.6f getter inline can move `this` to another register.** `UpdateSkidOrScrapeSpark_53A280` had `this` in
`esi` (original `edi`) and every other callee-saved register swapped with it; reading the car box through
`GetCarWidth_48A930()`/`GetCarHeight_48A950()` (9.6f 0x48A930/0x48A950) instead of the `SpriteShape` fields gave the
original's allocation. When 9.6f shows a small getter call, use the inline even if the field read looks
identical.

**Constant-in-register threshold.** In `Particle_4C::PoolUpdate_53D260` the original keeps 1 in `bl` for the
`timer = 1` stores and `return 1`. VC6 counts the byte uses of the constant before merging identical code:
ours needed 4 more. `-= 1`, `+= 1`, `>= 1`, `(u8)1`, `true` and a `u8 one = 1` local are folded first and count
nothing; a dword use makes the register constant 32-bit (`mov $1,%ebx`). The missing uses came from the
frame-delay condition written as `if (a) timer = 1; else if (b) timer = 1;` (VC6 merges the two branches, two
separate `if`s don't). Same mechanism as the duplicated `b22 = true` store in `Weapon::throwable_5DDFC0`.

**A parameter's dead stack slot as an output argument.** `CarPhysics::UpdateZPhysics_55AD90` has a one-slot
frame (`push ecx`) but needs two addressable dwords for `ComputeSlopeCorrection_55AB50(&x, &y)`. The original
loads the `Fix16 a2` parameter into `ebp` at entry and reuses its stack slot for the second output. Source:
`Fix16 a2_ = a2;` at the top (every later use through `a2_`) and `&a2` as the output; a separate local gets a
new slot and the parameter is then only loaded lazily. 9.6f (VC7) shows a plain local there, so this is VC6
slot reuse, not the original's variable. Check the frame size (`sub`/`push ecx`) against the number of
address-taken locals before adding locals.

**A 9.6f static helper must stay a class static.** 9.6f 0x42A630 (`GetFracValue`) is called with a hidden
return and the value by reference. Written as a file-local `static inline Fix16 __stdcall f(const Fix16&)` it
gave VC7 a different register allocation for the whole function (426 vs 66 lines); as
`static Fix16 Fix16::GetFracValue_42A630(const Fix16&)` the 9.6f code matched. Declare it in the header and
define it in the .cpp that needs it.

### Stubbed-out members and tool artefacts (fresh pass, Oct 6)

**A member whose class is stubbed with a byte buffer loses its constructor call and EH frame.** `ErrorLog`
held its `ofstream` as a `char[0x3C]` hack, so `ErrorLog::ErrorLog_4D94E0` lacked the `??0ofstream@@QAE@XZ`
call (`push $1` before it is the virtual-base "most derived" flag of the classic iostreams) and the EH
registration for the member. Under VC6 the classic `ofstream` is exactly 0x3C bytes, so the real member keeps
the following field's offset; it is used for `!defined(__clang__) && _MSC_VER <= 1200` only. Check a type's
size before swapping it in: compile `char c[sizeof(T) == N ? 1 : -1];` in a scratch .cpp with
`3rdParty/cpp_permuter/examples/gta2/compile.sh` (needs `GTA2_RE`); the compile fails when the size is wrong.

**`compare_callees_multiset.py` can report a phantom missing callee.** It listed
`ErrorLog::Write_4D9620` as missing from `Camera::ApplyCarVelocityCameraOffset_436200`, but mapping each
original `call` (relative to the function start) through `og_function_data_v105.csv` shows no such call.
Before adding a statement on the strength of that tool, resolve the original's call targets yourself.

**Compile variants in a mirror of `Source/`.** A directory of symlinks to `Source/*` with one real copy of the
.cpp (and, when needed, of a header) compiles with `compile.sh`, since the source's own directory heads the
include path. Several variants then score in parallel without touching `build_vc6/`, and a header can be
changed for one variant only (used for the `ofstream` member and for `operator+=` probes).

### Round-2 levers (Hud / MapRenderer)

- **An inline helper's parameter is a live range of its own, even when block-local** (`DrawPlayerStatsHelper_5D61A0`).
  Passing `gGtx_0x106C_703DD4` through a static inline (`GetPowerupSpriteIndex_5D61A0(pGtx, idx)`) adds one
  live range to the first block (N 8 -> 9) without changing code; that lifts `width` (tie 33) to the same
  priority as `base_xpos` (tie 13), so `width` is coloured first and gets `ebx` like the original.
- **Commutative operand order: declare the local before the global's first use** (`DrawRightSide_4EAF40`,
  `draw_bottom_4ED290`). VC6 puts the later-numbered operand first (numbering is first use in IL order). With
  `Fix16 z = ...` in the last gradient case, `z` is numbered after `gZCoordFp_6F6518` and the sum became
  `lea (%esi,%ecx)`; `Fix16 z;` at the top of the function and `z = ...` there gives `add %esi,%ecx` and the
  later `mov kTileTexSize,%eax; imul %esi`. In draw_bottom the declaration also raised the inline budget by
  28 (one more out-of-line operator+ got inlined); `if (texture_idx)` for `!= 0` took back enough size.
- **Call operand order: a call on a global object goes first, unless the operands read a field that was
  just stored** (`HandleCarDoorSounds_4182E0`, matched Oct 11). With a local `samp`, VC6 evaluates both
  `GetPlay(samp) + Random(samp)` and `Random(samp) + GetPlay(samp)` with the call on the global
  `gSampManager_6FFF00` (constant `this`) first (`SelectCarCarCollisionSound_412D40` and the close-door block). The open-door
  block of the original calls `Random` first, keeps the result in a stack slot across `GetPlay`, and pushes
  a `mov %eax,%edx` copy of the `get_samp_idx` result: that is the *same* source form as the close block,
  `field_14 = get_samp_idx(..); field_3C = 0; field_20 = Random(field_14) + GetPlay(field_14);`, with
  both arguments reading the just-stored field (the forwarded store value is a temp, kept in `edi` for the
  second call). Every spelling with a named local (`s32`/`u16` samp, `displacement`, `rate`, assignment
  chains in the argument, `+=` of the field) is 54-286. The `u16 samp_idx` the permuter found (34) only
  shortened the jump offsets.
- **A constant gets a register only when its colour priority stays positive** (`4182E0`, `509180`). A
  constant's priority is its refs minus live-through penalties. When the priority ends up negative, or the
  register would be pushed for that constant alone, VC6 folds it back to immediates. Removing one named
  local from the busiest block (for example reading a just-stored field instead) can flip it: in 4182E0 the
  zero constant went from prio -12 to the original's ebx, 286 -> 88.

**A register rotation that starts at a by-value return can be an inline cut-off.** In
`Ped::IsPedAThreat_465D00` the original's `mov (%eax),%eax` after the Max call (the deref merged with the
dying pointer, no round-robin pick) came from `MaxAbsDistance_42A6B0` inlined with `Max_41E130` cut off;
an explicit call to the named `Max_44E540` gives `mov (%eax),%reg` with a pick, and every later temp
rotates by one. Inline getters after the call (`get_idx_4219D0`, `get_wanted_points_433DC0`) set the
cut-off (`Scripts/inline_budget/inl.sh`), the target's `get_cam_x/y` the load order.

### A flag test VC6 threads away decides the block layout (`Object::HandleSpriteZCollision_5238B0`)

The landing code after the slope/non-slope split sits in the original after the non-slope `bAirborne = 1`
block and right before the shared tail, with its then-arm moved up to the slope path by dupB. With a
`goto LABEL_10` from the non-slope arm (or the code falling out of the slope arm) that layout is impossible:
the jump-target-first DFS (RPO, above) reaches the landing code through the non-slope `jl` first and lays it
out after that arm, whatever the source position. The original tested a flag after the if-else:
`bool bLanded = false; ... if (bLanded) { field_50 code }`, set on the three landing paths. VC6 threads the
test away on every predecessor (the flag never appears in the code), but at RPO time the test block is
reached first through the non-slope `else` (J -> T -> landing code -> tail), which is the original's order.
Side effects that confirm it: the then-arm keeps `mov %al,(%ecx)` (field_50 known == 1 after the compare) so
it no longer cross-jumps into the non-slope copy, and the two `bAirborne = 1` copies merge, since J now ends
in a `jmp`. When a block is laid out "too late" for the DFS, look for a threaded flag before layout tricks.

### What follows a switch decides which case keeps the merged tail (`CarDoorAlignmentSolver_545AF0`)

When a switch ends an arm that closes with a `jmp` over an `else`, its end label holds only that `jmp`, and codegen
retargets the case `break` jumps through it in source order. Cross-jumping then takes the last case as the target,
so cases 6/7 kept the merged `add` and cases 0..4 stayed separate (`sub mem,%esi`). A statement between the switch and
the `jmp` (a flag store the later threading removes) keeps the jumps in creation order: case 0 heads the list and
cases 1, 3, 4 jump into case 0's `mov K,%eax; sub %eax,%esi`. When the arm falls through instead (no `else`), the bare
switch gives case 0 and the same flag store gives case 7. `patch_c2.py --rank <line>:0` on the case 0 jump line shows
the effect before searching for the source change.

### A round-robin rotation can come from block order even when the layout matches (`CarDoorAlignmentSolver_545AF0`)

Codegen order is the RPO taken before the flag tests are threaded, and dupB later moves blocks, so two sources can
give the same final layout with blocks generated in a different order. A block whose first pick is forced (eax busy)
generates the same registers from two cursor positions, and moving it shifts the rotation of the blocks after it.
There, sw3 written as `else if (!bUnk)` after the `if (bFront)` switch, rather than in the `else` of `if (bUnk)`, moves
it ahead of the two angle blocks (4 picks each), which fixed an eax/edx swap in the next switch; dupB moves the angle
blocks to the same place either way. When an extra pick can't be found in the blocks just before the rotated one, look
for blocks that dupB moves.

### Bit field writes and explicit tests count in the inline budget (`ManageTrafficCarDirection_448CE0`)

A `field_24_bf.b4 = 0;` costs 13 front-end units, `field_24_flags &= ~0x10;` 7, and consecutive bit writes on one
field give the same code as the combined mask (`b13 = 0; b16 = 0;` and `&= ~0x12000`). A brace pair costs 2, a
`!= 0` 2..3. So when `inlsim.py` wants a bigger caller, look for flags the neighbours write as bit fields. Don't
reach for `if (0) { ... }`: its size counts, but so do the inline sites inside it. `if (bf.bN == true)` is not
neutral (VC6 compares the bit value). Bit writes of 1 at several sites can also keep the mask in a register
(`mov $0x10,%ecx`, `or %ecx,%eax`).

### `return`, `break` and the exit label's predecessor order (`ManageTrafficCarDirection_448CE0`)

C2 binds `return` jumps to the exit label in IL order (`0x10733AEA`), so they sit behind everything added later.
`break`s go to a temporary label first and are moved to the switch end head first, which reverses them. Label
merges (`0x10705614`) move a label's jumps head first, so a merged label's jumps end up in source order. Which copy of
identical return tails survives a cross-jump follows from that order; a C2 hook on `0x10704F8D` (logging the caller)
shows which step added each jump. Two identical tails can also stay apart because the cross-jump size estimate
(codegen order, before scheduling) is exactly 20: changing the statement order inside the tail changes it.

### Which operand of `field + global` is loaded first (`ManageTrafficCarDirection_448CE0`)

For a 16-bit `this->f + kGlobal`, VC6 loads the global and adds the field from memory when the field is referenced
elsewhere on the path; otherwise it loads the field first. A reference that comes after an `__int64` operation (a
`Fix16` division) doesn't count: `Ang16& heading = field_10_angle;` before the division in the
`PolarToCartesian_41FC20` arguments was needed. In that function it also depended on keeping the arrow block in a
second pointer (`pArrowBlock = pBlock`), unexplained.

### File-local constants and 32-bit widening (`ManageTrafficCarDirection_448CE0`)

A `static` global initialised in the TU and never written is copy propagated: `v = kAng180;` followed by `v - k`
loads the constant and keeps a copy in a register. The pass that widens a 16-bit op on two globals to 32 bits only
does it when both sit at 4-aligned `.bss` offsets, and the `.bss` order is derived from the names, so renaming a byte global can be
what puts an `Ang16` at 2 mod 4 as in the original.

### `Ang16` operators, not explicit `Normalized_406C20()` calls, for angle sums

A function that mixes inline normalizes with calls to `Normalize_406C20` usually wrote every site as
`a + b` / `a - b` (`Ang16::operator+`/`-`, 9.6f 0x40E5A0/0x40E5D0). The operator is inlined everywhere, and its
nested `Normalize()` only fits the nested budget (`budget / sites_left`) at the later sites, so the early ones call
the out-of-line copy (`CarDoorAlignmentSolver_545AF0`: 332 -> 60). Writing the out-of-line ones as
`Ang16(x).Normalized_406C20()` gets the calls but not the `s16 value` locals or the budget of the others.
The same code can come out of both spellings and still allocate differently: in `Map_0x370::AdvanceAlongRailwayChecked_4E7190`
(122 -> 38) the operator's locals are two more live ranges in the loop's turn block, which lifts that block's
`to_edge` (N * bw * savings, 120 -> 144) above two `ToInt` CSE temps (132), so it takes ebp and `dist` gets ebx.

### Three threaded flags and a trailing `if` move the exit block (`Ped::UpdateMovementTowardsTarget_4672E0`)

Matched by replacing all five gotos with structure VC6 threads away (206 -> 0, with the fixes below):

- **A block laid out after the null-path block, reachable only from the switch's default case**, is a flag
  tested after the switch: `if (bNextPoint) { ... bUnk2 = true; }`. The flag's test block is first reached
  through case 0's null arm (the `je` target of the DFS), so the block is laid out there; the default case's
  `jne` then goes straight to it (test threaded), and its `bUnk2 = true` threads the `if (bUnk2)` test too.
- **A case-1 failure that "jumps into" case 0's code** is the same: `bUseCurrentPath = true; break;` in
  case 1 and in case 0, with the code after the switch under `if (bUseCurrentPath)`. The empty case 0 block
  is threaded away so the jump table points at the shared code.
- **The exit block in the middle (`jcc exit` targets at 0x412) and the last block ending in its own
  epilogue copy** (dupB, `Scripts/flowopt/README.md`) come from the last source statement sitting *after*
  the big if/else: `if (bFindingPath == true) { ... } else { bGiveUp = true; } if (bGiveUp) { flee } if (bUnk2)
  { type check }`. The else arm (the `jne` target, explored first, laid out last) reaches the `if (bUnk2)`
  test with the flag known false, so VC6 threads it into `jmp exit`: the last block now ends in a `jmp`,
  dupB's first loop moves the exit up behind the type check's own `jmp exit`, and the last block gets an
  epilogue copy (with `pop %edi` scheduled into its `mov/and/mov` flag clear). With `return;` in the else
  (or the type check inside the then arm) the else falls into the exit and the exit stays last (38 vs 0).
  The early-return copy of the flee code (`else if (!bUnk1)`) is the same flag (`bGiveUp = true` and the
  rest under `if (!bGiveUp)`), which also makes the top `jne` and the `je` share one block as in the original.
- **A dead `mov type,%al` before `bUnk1 = true`** (in 9.6f too) is a `switch (type)` with two case labels
  whose bodies equal the default's: the front end folds the cases, the load of the switch value stays.
  `switch (type) { default: }`, `if (type) ... else ...` and `(type, true)` are folded completely.
- **The `lea/lea/mov (%eax),%eax` Max select with the deref merged** needs assigned (not initialised)
  locals and the ref-taking inline: `Fix16 a1; Fix16 a2; a1 = Abs(..); a2 = Abs(..); if (Fix16::Max(a1, a2)
  < k)`. `Max_41E130(a1, a2)` keeps both in registers (value select); `(a1 > a2 ? a1 : a2)` gives the select
  but an extra round-robin pick, so every temp after it rotates by one (206 vs 70).

### Per-site `(int)u8` conversion temps and a named `s16` per rng call (`Ped::StartCrossingRoad_45E4A0`)

414 -> 0 without changing the helpers (`IsBlockRoadTypeInlined_433470` -> `get_block_42A850`, both inline):

- **One `(int)z` for all four inlined lookups vs. a conversion temp slot per lookup.** A plain `u8 z` local
  passed to the four `u8` helpers is converted once (`mov home,%ebp; and $0xFF`, kept across the calls);
  the original stores `z` to a fresh slot and reloads it as a dword at each lookup (`mov %al,0x20(%esp)` ...
  `mov 0x20(%esp),%edx; and $0xFF,%edx`). That is what an *expression* argument gives: `u8 z = ToInt();`
  and `helper(x, y - 1, z - 1)` at every call (`dec %al` once, CSE'd, spilled to a byte slot, but the
  u8 temp passed to each inline is converted again). `s8`/`s32` locals and `const u8&` params don't do it.
- **`u8 y` (not `s32`)** gives the original's `mov %bl,slot; mov slot,%ebp; and $0xFF` for the unmodified
  `y` argument instead of a register `and`.
- **Four `get_int_4F7AE0(2)` calls with four distinct `movl $2` slots** (never shared with the conversion
  temps) are four named `s16` locals at function scope, each assigned `2` before its call, as in
  `ApplyAimJitter_46F1E0`; the temporaries of a literal argument share the dead temp slots instead. The
  `goto dispatch`s are a `do { ... break; ... } while (0)` (or an else-if chain), same code.

### An inlined sibling function, its nested budget, and function-scope locals (`Ped::IsThreatToSearchingPed_4661F0`)

294 -> match. 9.6f (0x437670) has search mode 1 as one call to 0x4371D0 = `IsPedAThreat_465D00`; 10.5 inlines it:

- **Write the call, not the expansion.** `if (gSearchingPed_6787DC->IsPedAThreat_Inline_465D00(this)) return 1;
  return 0;` gives what no goto copy of the body could: the inlinee's `return 0` paths thread into the caller's
  exit (`jcc 8FD` everywhere, one `xor al,al` epilogue), its two block-scoped `player_idx` get *separate* slots
  (inlined locals never share, unlike in the standalone 465D00 where they share 0x24), and the second IsRespect
  site's `test %al; jmp` into the first site's tail appears by itself.
- **The nested budget decides what the inlinee calls.** After charging the 1399-node inlinee the nested budget is
  42, so `IsInvisibleOnFoot_433DA0` (header inline) is called out of line only if its front-end size is above
  that: `return a && b;` is 35 (free, always inlined), the matched copy's body `if (a && b) return 1; return 0;`
  is 47. `HandlePedHitByObject_45D000`, which inlines it, has a nested budget of 71. Spellings measured with
  `inl.sh -a`: `if/else` 53, nested ifs 54, two early returns 57, with a pointer local 62, if/else/else 69.
- **Locals that never share a slot are function-scope.** The original's `dx`/`dy` of mode 4, `dx`/`dy` of mode 5
  and `dz` each have their own 4-byte slot (0x3C..0x4C) while the mode 1/3 temporaries pack into 0x28..0x30. Five
  function-scope `Fix16` (distinct names per mode) give that (84 -> 4); block-scoped ones share (12 lines of
  slot moves), one shared pair 124.
- **A 2-byte `Ang16` reloaded as 16 bits** (`mov 0x14(%esp),%si` right after the out-of-line ctor, then two
  `cmp` on `si`) is a function-scope `Ang16 rel` assigned from the ctor's temporary (RVO: the ctor's `this` is
  `rel`'s 2-byte home) and enregistered in `si`. `Ang16 rel` in a block, `s16 r = rel.rValue`, `(s16)`, `const`
  and reference spellings all give a 4-byte slot and `mov slot,%esi`; `rel.AssignNormalized_409300(...)` on a
  default-constructed local keeps the `movw $0` init and loads at the first use. The enregistered copy of the
  atan2 result before `GetRotation()` (`mov (%eax),%si`) is a function-scope `Ang16 a` too (9.6f default-constructs
  three Ang16 at entry: a, rel, range).
- **Arguments as getters in each arm** (`IsProbePathClear_4E5640(..., pS->get_cam_x(), get_cam_y(), get_cam_z(), ...)` in both
  calls, as 9.6f): head merging hoists the three loads above the `je` with the type compare in between
  (`mov type,%ecx; mov 1B0,%edx; cmp $2,%ecx; mov 1B4,%ecx; mov 1AC,%eax`); `sx/sy/sz` locals load them up front
  in a different order and register.

### Huge functions: C2 tracks 1024 optimizer entries (`CarAI::UpdateStateMachine_44E560`)

C2's global optimizer numbers "entries" per function (C2 `0x1073c33a` on, check `cmp eax,400h` at
`0x10755778`): one per scope that has locals (inline bodies included), then one per symbol (front-end locals and
temps, inline parameter bindings including `this`, inline-body locals), then the memory expressions in IL order.
Only the first 0x400 are tracked; past that, inline parameter temps and block-local variables are no longer
forward-substituted, so they become live ranges and shift registers from that point of the function on. Only a
function of thousands of lines gets there. Levers, by cost:

- a named local in an inline body: 2 entries per expansion (`Fix16 operator-` with `s32 value`: ~100 in
  UpdateStateMachine_44E560), and 5 front-end nodes;
- a block-scoped local: 2 (marker and symbol); a function-scope one: 1;
- an unused, uninitialised `s32 x;` in an inline body that has no other local: 1 marker per expansion, no node,
  no IL (a second one, or one in a body that already has a local, adds nothing);
- the plain entries are counted over the whole function, so their place doesn't matter, only the total; what
  moves a memory expression past the cap is its IL order (an `if (!(a && b)) {X} else {Y}` written as
  `if (a && b) {Y} else {X}` moves X after Y).

`Scripts/usm_44e560/c2cap.py K` builds a C2 with the limit at 0x400 + K: a near miss that matches at some K
lacks or has extra entries.

### Which operand C2 loads first in a commutative operation

Before code generation C2 sorts the operands of an add/multiply (sort `0x1070A16E`, key `0x10708766`),
descending, stable, and loads the first one. Keys: a compiler temp (class 3) `(n << 6) & 0xffff`; another symbol
`((n & 0x7ff) << 5) ^ (n >> 11)`, where n is the symbol number; a memory operand on a CSE temp
`((cse & 3) << 14) + small`. So the order depends on numbers, not on the source order of the operands:

- front-end locals and temps are numbered in 32-number blocks as they first appear, inline locals continue
  after the last front-end number: adding or removing a named local shifts every later inline local;
- CSE numbers count distinct expressions in IL order: writing one of two twin compares differently
  (`3u < x` vs `x > 3u`, `== 1 ? 50 : 10` vs `!= 1 ? 10 : 50`) adds one, writing both the same way adds none.

### `test reg,reg` vs a zero register on a null test

With a constant-0 live range (several `= 0` stores nearby), `if (p != 0)` on a pointer variable becomes a use
of it: `xor edx,edx; cmp edx,eax`, and the stores of both branches then share that register. C2's
predicate `0x107129B0` (pass `0x10711F93`) leaves the 0 as an immediate, giving `test`, only when the compared
operand is a register value (a call result compared directly, a temp); a variable always becomes a use, however
the test is written. A call between the test and the stores breaks the link too
(`PublicTransport::BusesService_579CA0`). So does a register-allocation region boundary between the compare
block and the stores: in `CarAI::UpdateStateMachine_44E560` the original's `test %eax,%eax` and block-local
`xor %eax,%eax` come from a flag set after the stores and tested later (`flag = 1;` instead of `return;`), which
VC6 threads away but which changes the block graph the regions are built from.

### Duplicated early-return blocks shift the round-robin cursor (`Char::UpdateImmobilized_5520A0`)

Identical `if (...) { kill; return; }` blocks are merged after register allocation, so writing three separate checks
instead of one `||` condition leaves the same bytes but each copy makes its own round-robin picks before the merge.
Here the reload of `field_7C_pPed->field_184_pObj2C` after the checks is a round-robin temp in the original (not a
named local), and it only lands on the right register once one more copy has been generated before it. Pointer or
reference locals, helper inlines and if/else or `goto` layouts do not move the cursor; the separate blocks do.
Inline parameters used once are evaluated where they are used, not at the call; used twice they become variables.

### Offset-0 fields sort as the struct itself (`Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0`)

In C2's commutative operand sort (by symbol number, see "Which operand C2 loads first"), a field at offset 0 of a
local struct uses the struct's own symbol number, while other fields get a late-numbered symbol of their own. So
for `vel.x + dx` the load order follows the declaration order of `dx` against `vel`, and for `vel.y + dy` it does
not. Declaration order also sets the order in which split live ranges are reloaded (`ypos` before `xpos` here).
The last point of that function was one round-robin pick supplied by the `Fix16(0)` temporary of `SetXY_432860`.

### Live-range splitting changes at 100 blocks (`Map_0x370::AdvanceAlongRailway_4E6660`)

When a live range fails to colour, C2 splits it by the block-region walk (`0x107429ee`) only if the function has
100 or more blocks at the colour pass (`[0x1079e88c]`, counted by `0x1071BBC7`) and the failed set has 3 or more
ranges; otherwise each range goes through the per-range carve `0x1074338e`, which cuts elsewhere. A near miss that
differs only in which piece holds a constant (`push $1` vs `push %ebx`) in a function of about 90 to 99 blocks
is probably on the wrong side of that threshold. Blocks that leave no code still count: a `do { } while (0)`
macro body ending an if-body that is followed by code, a ternary-returning inline used as a temporary (its else
arm keeps its own block until coalescing), a user label next to a compiler label. Unused labels, dead stores and
flag inlines are removed earlier and do not count. Here the two helpers are `do/while(0)` macros (9.6f has no
call for them even with `/Ob0`, so the original had macros or open code), which takes the function from 94 to
102 blocks. Deleting unused inline members from a class header changed another TU's codegen (`Particle_4C`),
so unused members stay.

### Early returns charge a destructor site per live point (`ParticleManager::GunMuzzelFlash_53E970`)

With `/GX`, every `return` adds an inline destructor site for each destructible local alive there, and those sites
share the `sites_left` budget with the real helpers. A function written with early returns can then put its
operator copies out of line where the original (written as nested `if`s with one exit) keeps them inline, even
though the merged bytes of the exits would be the same. Here the five tracked `Fix16_Point`s (EH state 4 at entry)
and the three of the car branch (state 7) only reproduce the original once the early returns are gone; the unused
sin/cos products are a `PolarToCartesian_41FC20` call whose results are not read, and calling `get_x_y_443580()`
by name instead of spelling the loads avoids a charged site. Sub-block scalars (`half_w`, `half_h`) declared at
the car-block level, not inside each section, give the original's registers.

## TODO: Car field_A4 / field_A6 are both a bitfield and a mask word

`field_A6_turn_flags` and `field_A4_light_flags` are unions of a raw byte and a bit field struct (`CarTurnFlags8`,
`CarLightFlags8`). The original source can only have used one form. For `field_78` the 9.6f helpers `IsFlagSet_411930(flag)`
and `AddFlags_421890(flag)` take the mask as a parameter, so it is a mask word and has no bitfield (now `car_flag` masks).
For `field_A6` the 9.6f helpers (`IsTurnRight_42AC20`, `SetAIHalted_421540`, ...) have one fixed bit each. They compile
identically as bitfield accesses (getters must compare `== 1`) and as masks, so the evidence does not say which the
original used. `field_A4` still has mask sites (`& 0x1C` over three bits, `= 0` clears), but they don't decide it either:
VC6 compiles `!b2 && !b3 && !b4` (or `b2 || b3 || b4`) on a bit field to the same `test byte, 0x1C`, and eight single-bit
clears in a row to one `mov byte, 0` (probe, Oct 29). The clears sit among whole-field resets next to `field_78_flags = 0`,
which reads like a mask word. To decide later: pick one form per field, convert every site, and keep the match count.


## Division, CSE and statement placement (`MapRenderer::Draw_4F6A20`)

- **64-bit `Fix16` division: the divisor is loaded first when the numerator is a variable.** In
  `((__int64)a << 14) / b` VC6 loads and sign-extends `b` first when `a` is a symbol (a global, a parameter,
  or a local with a second use or a use in another block) and `a` first when it is an expression. A local
  used only in its own block is forward-substituted, so it behaves as an expression; a second use, or an
  empty `if` on it or on anything else between the definition and the division, keeps it a variable.
- **CSE runs before multiply expansion.** `x * 16384` is matched by the CSE pass as a multiply and only
  becomes `shl $14` later, so it is recomputed where `Fix16(x)` (a shift from the start) would share the
  earlier shift of the same value. Use it where the original recomputes a shift VC6 would otherwise reuse.
- **A local used twice in one block is computed where it is declared**, not at its first use: the
  declaration's position sets where its code is scheduled.

## Block layout levers (`sound_obj::HandleVocalStreamSwitching_57DF10`)

- **`do { } while (0)` keeps a jump block alive.** In `do { if (a) { if (!b) { X; goto done; } } else if (c) { ...;
  goto done; } } while (0); S` the `!b` test's fall-through stays a separate `jmp S`: the early jump threading
  removes ordinary pure-jump blocks but not this loop test block. After FlowOpts cross-jumps X away this gives
  `je X'; jmp S`, and dupB moves S's head up behind it. Try it when the original has a `jcc` into a merged tail
  followed by a moved block while the plain `if` gives `jne S` with the arm falling through. `goto restart`,
  `for (;;) { break; }` and `while (true)` do not do this.
- **`goto done` instead of `return` reorders the exit list.** `return`s are inserted at the head of the exit
  label's jump list in reverse IL order; a `goto` to a final `done:` is a plain jump behind them. Turning a later
  `return` into `goto done` makes an earlier block's `return` the kept target (P0) of the cross-jumps.
- **The jmp-vs-fallthrough matcher stops at a conditional jump on the jumper side** (`0x1072fa19`, checked at
  `0x1072fa60` with `[0x107AC0B4]` set); the list matcher does go through `jcc`s with the same target. Two copies
  of a block that contains branches cannot fully merge through the fall-through path, which is why a
  two-copy source form stalls.

## A frame or register gap can be a logic bug (`TrafficLight::Init_5C1D00`)

Before treating a 4-byte frame difference or a register swap in a long function as allocation, check every push
sequence of the side-by-side asm against the source arguments. Here an offset applied to x instead of y left a
plain `Fix16(y)` that VC6 shared with another shift through a cross-block CSE temp: one extra slot, and the
x/y/this priorities reordered. Twenty spelling tries could not fix what was a wrong argument. Two related
rules: `Fix16(v + i)` in a loop is strength-reduced into an induction register initialised after the loop guard
(an explicit `Fix16 it(v); it += Fix16(1);` initialises it before), and an implicit `Fix16` argument conversion
keeps the build-in-slot shape where an explicit `Fix16(y)` pushes the shifted value directly.

## Two bounded inline sites fix the number of sites between them (`Ped::CalcApproachPointNearTargetPed_4645B0`)

When the original inlines a callee at one site and not at the next (Normalize at 67: inline at
`(B - 41) / k >= 67`, out of line at the next `+=`), the budget there is fixed to a window of width about 41 for
each count k of sites left. A second bounded group later (the else branch's four inline `-=` and its out-of-line
polar) fixes a window for the budget there too. The charges between the two are fixed by the inline decisions,
so the number of sites between the groups is forced: a getter instead of a field access moves one window by 67
against the other, and no caller size or free site elsewhere can compensate. Solve these windows before trying
caller size changes. Measure on a copy with `WIP_IMPLEMENTED` removed: `inl.sh` compiles the file as is and the
macro adds 32 caller nodes.

## A register load before an operator tells a getter from a field (`Ped::CalcApproachPointNearTargetPed_4645B0`)

`a - pTarget->get_cam_x()` loads the getter's by-value result into a register and subtracts it
(`mov 0x1ac(%eax),%ecx; sub %ecx,%edx`); `a - pTarget->field_1AC_cam.x` folds the memory operand
(`sub 0x1ac(%eax),%edx`). Check this before choosing fields to fix an inline budget: a getter is a free site
that moves the windows, and the asm says which one the original had.

## A dead `Fix16` operator is deleted but still charged (`Ped::CalcApproachPointNearTargetPed_4645B0`)

VC6 removes the code of a dead `Fix16::Abs(x);` or dead `Fix16` operator (`a - b;`, `a * b;`) but the inline walker
has already charged it to the caller's budget as one site, with its nested calls (Abs: 57 + 42). Nothing that goes
through `Ang16::Normalize` or an out-of-line call disappears this way. When the inline windows prove the original
had extra charge with no visible code, this is the only route: in CalcApproachPoint a dead `Fix16::Abs(radius);`
after the atan2 line, plus one raw `.mValue +=` in the default (one free site fewer), moves the else polar's nested
budget from 84 to 47 and matches. Document it as a reconstruction, see `docs/match_attempts.md`.
## A file-static global allocates differently from an extern one (`ScriptThread::SCRCMD_STORE_CAR_INFO_509180`)

C2 gives a `static` (internal linkage) global symbol kind 8 and an extern global kind 7, and the kind-8 one is
split into more colour webs, which changes the priorities of everything live across them. When a function that
uses a global is a pure priority puzzle, try the global as a `static` in the TU (all its users then have to
move into that TU). A hint in 9.6f: VC7 keeps a static in a register across stores through pointers and
across calls to inline helpers that do not write it, where an extern global is reloaded.
## A call result used right away and kept for later wants two variables (`Map_0x370::IsMoveOntoSlopeTileBlocked_4E0130`)

In region-walk mode (100+ blocks) a block that contains a call has no free register, so no successor can join its
region. A variable defined by a call, tested, used in the then-block and also used much later is split there: its
then-block piece is a reload (`mov slot,%ecx`) even when the original reads the field straight from eax. If the
original uses eax there, the near use is through a second variable (`p = Get(); pKeep = p; if (p) use(p);`): the
short web is coloured eax and the long one stays spilled. VC7 `/Ob0` (`Scripts/compile_vc7.sh`) against 9.6f is a
quick oracle for this kind of first-block allocation. Related: `!MACRO(a && b)` and `MACRO(a && b) == false`
compile to the same tests but leave different blocks, which can change which identical tails are cross-jumped.

## The 9.6f build as a variable-identity oracle (`Frontend::ChangeMenuPage_4B3170`)

When only stack slots differ, compile the function with VC7 (`Scripts/compile_vc7.sh`) and score it against 9.6f.
VC7 packs locals by lifetime, so which locals share a slot there shows whether two uses were one variable or two
(here one `stage_idx` was three variables in the original, and a `bonus_count` was two). A register rotation that
differs in one block can come from an earlier block (a `Fix16(410)` temporary in CREDITS). Byte locals that
share a 4-byte granule in VC6 can move when the 4-byte locals above them are split or merged, even when the
1-byte list order and the walk positions stay the same.
## The scheduler tells field stores apart per base pointer, 32 locations at most (`Frontend::SetupMenuStringsOptionsElements_4B0220`)

Whether two memory instructions get a dependence edge in the list scheduler (and so whether constant defs,
`add $0xC,%esp` and loads can move above the stores) depends on how C2 numbers the locations, not on the offsets
alone. The rule, from C2 SP4:

- The graph builder (`0x1072a8ab`) adds RAW and WAW edges through `0x1072b509` and WAR edges through
  `0x1072caad`. Both call the alias test `0x1070283e`, which for two `[reg+disp]` operands only compares their
  points-to indexes (`[op+0x1c]`, `0x107027c1`): same index or index 1 means alias, two location entries of the
  same base alias when `(1 << bit(B)) & mask(A)`, anything else is an intersection of points-to sets.
- Location entries are built at `0x1073ac1f`. Walking the IL in order, every `[base + const]` access with a
  distinct (offset, size) is added to the list of its base pointer, at most 0x60 per base (and 0x400 minus the
  symbol count in all). The list is built by prepending, and bits are given from the head: the last 31
  locations of a base, in first-appearance order, get bits 0 to 30, every earlier one shares bit 31 and so
  aliases all the others that have bit 31. Overlapping locations also take each other's bits. Locations past
  the 96th are not tracked and alias everything on that base.
- The base is the pointer the source writes through, before it folds into `esi + disp`. `this->a[0].x` and
  `this->a[7].y` share `this`'s list; `pPage->x` with `MenuPage* pPage = &a[k]` (or a reference, or one
  pointer variable reassigned per page) gets a list of its own for each value, and the output is still all
  `off(%esi)`. Two different bases alias each other through their points-to sets.

So in a long run of stores through one base, everything but the last 31 locations is chained, each store one
height above the next, and a constant's def lands two stores before its first use. 4B0220 (375 stores through
`this`) only matched once each menu page went through its own pointer: the stores of a page are then unchained,
equal height, and they issue in IL order after all the constant defs of the block, as in the original. With
unchained stores the store order is the statement order again, and the source can keep the natural one (type, x,
y, shape per element). `Scripts/x87_sched/alias_log.py` builds a C2 variant that logs every alias test and
location entry (`@A`/`@D` lines in `last.log` next to the `sched.sh` output).

## Static initialisers (`$E` functions)

The `.CRT$XCU` entries of 10.5 point at compiler-generated `$E` functions, which no marker can check. For a global
with a dynamic initialiser the entry is `jmp $E1` and `$E1` does the work; for an object with a destructor it is
`call $E1; jmp $E2`, `$E2` passing the destructor thunk to `atexit`. A global array with a constructor call per
element (`DEFINE_GLOBAL_ARRAY_INIT`) or a global object with a constructor gives the same shapes, in definition
order within the TU.

- VC6 compiles the `$E` functions after the whole TU, so an `inline` constructor defined further down the .cpp is
  still inlined into the array initialiser. The budget is the usual one (2 x the initialiser's front-end size): the
  first elements are expanded and the rest call the out-of-line copy, which VC6 emits at the constructor's
  definition, so a `MATCH_FUNC` there keeps working (`gmp_map_slope` 0x4E5B30, `CodeObjectTemplate_6C` 0x531860,
  `MapObjectOverride_54` 0x532FB0).
- The cut-off pins the constructor's size: `gmp_map_slope` takes `s32` arguments for its byte fields (size 90, 31
  of 64 expanded as in 10.5), `u8` ones give 87 and one element too many.
- Literal arguments need `const T&` for the reference parameters; a `-1` passed to an `s8` parameter is
  `push 0xffffffff` at the out-of-line calls, `0xff` for a `u8` one.
- Out-of-line `Fix16` operators in an initialiser call the operator's own COMDAT copy, not `Multiply_408680` or
  `Negate_4086A0`: same bytes, different symbol.
- Still open: `gMapObjectOverrides_6FC5F8`'s initialiser (0x5323B0) differs only in where six loads and stores
  sit in the first two scheduling windows.

## Other retail builds

Besides 10.5 and 9.6f, the 8.9 demo (Sept 1999), 9.6, 10.1 (Russian) and 10.5 Japan (Dec 1999) exist. They are
the 1999 source, not ours: 9.6, 10.1 and Japan have the same `CarAI::UpdateStateMachine_44E560` once
addresses are masked, and Japan's objects have no `@comp.id` in the Rich header (a VC5-era compiler, not VC6).
No VC6 toolchain (RTM, SP3 to SP6) reproduces them better than SP4: over 687 matched functions in 9 TUs, SP4
output equals Japan for 424, RTM for 411, and where they differ Japan never agrees with RTM alone. They are
useful as structure witnesses, with full `/O2` inlining like 10.5: statements and flags that SP4 threads away
are still visible there (the `%bl` flag of USM's follow_behind), and so are cases or helpers removed later
(USM's alongside `task_type` switch had a dead `case 1` in 1999, hence two more jump tables). They are not
oracles for register allocation, scheduling or the inline budget.

## A merged-into cross-jump target accepts one-instruction matches

The cross-jump cost check (`Scripts/flowopt/README.md`, rule 3a) adds the larger of the two jumps' running totals
to the matched size, and every merge raises the target's total to at least 20. So the first real merge into a
target P0 makes every later candidate in the same list that shares only its last instruction with P0 (typically a
`call` worth 11) merge too, unless that candidate was already compared and rejected before the first merge (a
rejected candidate is not compared with the same target again). With several register classes of otherwise
identical tails (round robin), the classes then collapse into one chain instead of one tail per class.
`@C` lines of the `cjlog` variant show the sum and the totals; `--noacc` shows what the function would be
without the term. `DMA_Video_LoadDll_5EB970` is the known case: the original keeps one tail per class, which
stock VC6 SP4 only gives for a predecessor order grouped by class (not a source order), while `--noacc` gives a
byte match with the plain source. The game itself needs the term (19 matched functions change without it), and
the function is byte-identical in 9.6f (a VC7 build), so it comes from a prebuilt library compiled by another C2.
