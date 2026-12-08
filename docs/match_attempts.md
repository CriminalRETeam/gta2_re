# Match attempts

A log of functions that were worked on and still don't match, with what was tried.
Read the entry for a function before working on it, so the same ideas aren't tried
again. General VC6 patterns belong in `matching_quirks.md`; this file is per function.

For each entry: the closest the function got, what the remaining diff looks like, and
each thing that was tried and what it changed. When a function finally matches, delete
its entry here and add the trick that did it to `matching_quirks.md`.

Target asm comes from the `claude/target-asm` branch (`compare_target_asm.py`, see
`CLAUDE.md`).

## NetUi::SetGameSpeedTextLabelAndSlider_51CFC0 (STUB)

The existing body is right. The original has a full copy of the
`GetString_519A00` + `SetDlgItemTextA` + epilogue sequence in every case, lays the cases
out 2, 1, 0, default, and reloads `game_speed` from the stack (`mov 0xC(%esp),%eax`) for
the default, although it is still in `esi`. Ours tail-merges the cases into one call and
puts the default first.

Tried, all still tail-merged:
- `switch` with a `SetDlgItemTextA` per case and `break` (the existing body).
- One `pText` local set in each case and a single `SetDlgItemTextA` after the switch.
- `return` in each case with the default call after the switch.

Ideas not tried: `game_speed` as a by-value struct or a different type (to explain the
reload), or the function being a static `__stdcall` (it never reads `ecx`).

## ScriptManager::LoadStringTbl_5121E0 (matched)

Matched (2026-10-09). Two things were needed:
- Both loops as plain `while (total < tableSize)` loops: the original's `test %ecx,%ecx; jbe` before the
  second loop is the rotated `while` on the zero-extended size, not `if (tableSize) do {} while`.
- The dead `edi = (len + 9) & ~1` in the first loop comes from an `if ((len & ~1) == len)` whose two arms are
  identical (`total += len; p += len;`). VC6 (and VC7, 9.6f has the same code) merges the arms after it has
  already allocated the compare's operand, so the `mov %eax,%edi; and $~1,%edi` stays without a compare.
  The constant and the compare don't matter (`> 8` gives the same code). That extra live range is also what
  gives loop 1 and loop 2 the original's registers; the `while` form alone was 94.
Found with a VC7 harness against 9.6f 0x475D30: every dead-value spelling (locals, unions, arrays, statics,
dead copies, folded reads, `/2*2`) is removed by both compilers except a loop-carried accumulator (keeps
the `add`) and the identical-arms if/else.

## NetPlay::SendKeepAlive_521D20 (WIP)

Ratio 0.690. Same shape as the matched `Send_521DB0`, `Send_521E40` and
`NoRefs_Send_521C80`: `memset` a `Packet_SubType_3`, fill it in, `MakeSendData_51F420`, then
`IDirectPlay3::Send`. The payload is a single byte, 2. The original keeps the 2 in `ecx` for
both the `keep_alive` byte and `field_4_sub_type`, and does all the stores before the
`lea`s and pushes for `MakeSendData_51F420`. Ours computes the `lea`s and pushes early and
stores the 2 through `eax` after the first push.

Tried (0.690 unless noted):
- `keep_alive = 2` before or after `field_4_sub_type = 2`, both after the `memset`.
- `char_type keep_alive = 2;` declared after the `memset`.
- `keep_alive` declared before the other locals, assigned after the `memset`.
- `keep_alive = 2` before the `memset` (0.357, the 2 goes into `eax` and the zero into
  `ecx`).
- `char_type keep_alive[1]` set before the `memset` (0.357).

What fixed the similar `Send_521DB0` was declaring the payload struct first and filling it
in before the `memset`. That doesn't work for a plain `char_type`. What fixed `SendPing_51EF60`
was putting the payload's `memset` after the header stores. The equivalent here,
`keep_alive = 2` after the `field_D` store, gives 0.619.

## NetPlay::MovePlayerToGroup_520040 (WIP)

Ratio 0.692. Moves player `toFind` from `pStru` to `pDst` through `AddPlayer_51E9C0` and
`FreePlayerSlot_5201A0`. Branch layout matches with the nested form (the call inside the loop's found
branch, `break` on failure, one `return 0` at the end). The registers don't: the original
has `this` in `ebx`, `pStru` in `ebp` and the result 1 in `edi` across the `FreePlayerSlot_5201A0`
call (`mov $1,%edi` ... `mov %edi,%eax`). Ours has `this` in `edi`, `pStru` in `ebx`, and
`mov $1,%eax` after the call.

Tried:
- Early `return 0`s with the call after the loop (the failure blocks get laid out
  inline).
- `s32 bMoved = 1;` before the `FreePlayerSlot_5201A0` call and `return bMoved;` (no change), and
  the same with the call after the loop (0.615).

## NetPlay::EnumAddress_cb_51E030 (WIP)

The `EnumAddress` callback. For `DPAID_INet` it walks the double-null-terminated ANSI
address list, widens each entry with `MultiByteToWideChar` (IAT 0x5FE054; 0x5FE058 is
`lstrlenA`) and passes it to `PushConnection_51E0E0`.

The original keeps a "done" flag in `lpData`'s stack slot. It zeroes the flag at entry,
tests it once before the loop and sets it when the list ends, but the loop condition is
a second `lstrlenA` call. VC6 normally optimises such a flag away completely. What
reproduces it: `volatile BOOL& bDone = *(volatile BOOL*)&lpData;` plus
`if (!bDone) do { ... } while (lstrlenA(pAddress));`. This may also help with the
"flag tested at the top of a loop" entry in `matching_quirks.md`
(`RouteFinder::SearchToDest_589E20`).

Still different: the original pushes `ebp` in the prologue and loads `lpContext` into it
before the flag test. Ours delays `push %ebp` until after the flag test. `lstrlenA` and the
new buffer also use `esi`/`edi` the other way round. Tried: moving
`NetPlay* pThis = (NetPlay*)lpContext;` to the top of the function (no change).

Tried before the volatile trick (the flag gets optimised away in all of these):
- `while (!bDone) { ...; if (!lstrlenA(p)) bDone = TRUE; }` with a plain local.
- `if (!bDone) do { ... } while (lstrlenA(p));` with a plain local.
- Reusing `lpData` itself as the flag (`lpData = NULL;` ... `lpData = (LPCVOID)1;`).

Oct 5 (86 lines): `lpContext` used directly and `pWide` at function scope: no change.

Now 16: a plain (non-volatile) `BOOL&` flag, `while (!bDone)` and two trailing `lstrlenA` ifs give the
original's registers and entry push. Left: VC6 drops the entry flag test and keeps the bottom one, the
original the reverse. Non-volatile with the entry `if (!bDone)` folds it (70); volatile gives the right
flow but the wrong prologue (86).

## InputDevices::SetAltKeyState_498CB0 (WIP, was STUB)

Target: `mov 4(%esp),%eax; shr $7,%al; mov %al,gAltKeyDown_67B80C; ret $4`. It loads the whole
dword, then shifts only `al`. Every spelling below compiles to a byte load
(`mov 4(%esp),%al; shr $7,%al`), or to a dword shift plus `and $1,%al`. Tested in a scratch
TU with `build.py --single_cpp ../build_vc6/scratch_t.cpp`:

- byte load: `(u8)a1 >> 7` with `a1` as `u32`, `s32`, `u8` or `char_type`;
  `(u8)(a1 & 0x80) >> 7`; `((u8)a1 & 0x80) >> 7`; `(u8)a1 / 128`; `*(u8*)&a1 >> 7`;
  a copy through a `u32` local; an inline `u8 HighBit(u8)`; a 4-byte struct/union
  parameter (`S4.b0`, `U4.b[0]`, `(u8)S2.w0`); a `u8` bitfield.
- dword shift + `and $1,%al`: `(a1 & 0x80) != 0`, `(u8)(a1 >> 7) & 1`,
  `(a1 & 0xFF) >> 7`, a `u32` bitfield.
- `mov %al` + `test` + `setl`: `(char_type)a1 < 0`.

Now an implemented WIP at 2 diff lines. About 20 more spellings also give 2.

## NetPlay::EnumSessions_51E650 (WIP)

Ratio 0.915. Enumerates sessions: with `field_4` set it loops on `DPERR_CONNECTING`
(PeekMessage/Translate/Dispatch, `Sleep(500)`), then calls again with
`DPENUMSESSIONS_STOPASYNC`. Otherwise it calls once with `AVAILABLE | ASYNC`. Returns
the session count, 0 on `DPERR_USERCANCEL`, -1 on failure. `EnumSessions_cb_51EAE0` had to
become `static __stdcall` to be passed as the callback (it never used `this`, and it
still matches).

The code is right. Only the layout of the return blocks differs: the original has a
single `or $-1,%eax` return block at the very end, which every "not DP_OK" check jumps
to. The "`hr != DP_OK` -> -1, else return count" check sits right after the
STOPASYNC call, and the else branch's `jge` jumps back up into it. Ours gives each
failure its own return block.

Tried:
- Separate `if (hr != DP_OK) return -1;` in each branch (0.915, best).
- One shared `if (hr != DP_OK) return -1; return count;` after the if/else, with the
  STOPASYNC call under `if (hr == DP_OK)` (0.901, the shared check goes to the end).
- The shared check at the end of the `if` branch under a label, with the else branch
  doing `if (hr >= 0) goto check_result; return -1;` (0.894).
- The same with every "not DP_OK" check as `goto failed` and `failed: return -1;` at the
  very end (0.894: VC6 copies the check into the else path instead of jumping back).

## Stubs that aren't normal functions

These had `STUB_FUNC` markers but are compiler-generated in the original:

- `NetPlay::vdtor_51D7B0` (NetPlay's scalar deleting destructor) and
  `NetPlay::static_dtor_5E4DD0` (the `atexit` destructor for `gNetPlay_7071E8`) now match,
  written out by hand: `this->NetPlay::~NetPlay(); if (flags & 1) operator delete(this); return this;`
  and `gNetPlay_7071E8.NetPlay::~NetPlay();`. The qualified call stops a virtual dispatch,
  and VC6 turns the second into `mov $gNetPlay,%ecx; jmp ~NetPlay`.
- `PedGroup::DestroyGroupArray_4C8E60` (0x4C8E60): the static destructor for the global array of 20
  `PedGroup`s (`push ~PedGroup; push 0x14; push 0x44; push pedGroups_67EF20; call ??_M`).
  Our build generates the same code as `_$E5` for `DEFINE_GLOBAL_ARRAY(PedGroup, ...)`, but there
  is no way to put a marker on it: a `MATCH_FUNC` before the array definition is followed by
  `_$E7` (the init wrapper), and the verifier skips `$E` symbols ("not in the build"). Plain
  C++ can't name `??_M` or take a destructor's address. Now an implemented WIP (12 lines): a
  wrapper struct (`PedGroupArray_4C8E60`) whose destructor holds the `??_M` call, but VC6 doesn't
  inline it, so ours is `mov ecx; jmp`.
- `cSampleManager`'s marker was on 0x58D400, which is the static init thunk for
  `gSampManager_6FFF00` (`mov ecx; jmp ctor`; 0x58D410 registers the `atexit` destructor and
  0x58D420 jumps to `~cSampleManager`). The constructor is at 0x58D430, which had no csv row.
  With the row and the marker moved, it matched once its three handle arrays were cleared with
  loops instead of `memset`. The `memset`s picked other zero registers and instruction order.
- The `crt_stubs.cpp` functions (`malloc`, `free`, `fopen`, ...) are the static CRT.

## NetPlay::DecodeReceivedPacket_51F210 (WIP)

Rewrites a received packet in place: copies it to a 64-byte local, writes a 5-byte header
(bytes 0-4) chosen by the first byte (cases 1-9, unknown is `FatalError` 1073), copies
the payload to offset 5 and returns the new length. The fatal error's source file name
is a guess.

Ratio 0.628 (both versions below). The logic is right, the registers aren't. The
original keeps the constant 3 in `ebx` (for `and $3` after the `rep movs`, the type-3
header byte and the case 4 length), the result length in `ebp` (zeroed at the top,
`mov %ebp,%eax` at every exit), and spills `pPacket + 5` into `pPacket`'s own stack slot.
It also reloads `pBytes[4]` from memory before computing `pBytes[2] = pBytes[4] + 2`.

Tried:
- `return` in each case (the default then gets its own epilogue after the fatal error).
- A single `len` result with `break`s (VC6 still turns it into constants per case).
- A packed 5-byte header struct instead of `u8*` indexing (0.628, the `pBytes[4]` reload
  still doesn't appear, the header stores get reordered).

The missing code after the `FatalError_4A38C0` call in the target is only the csv size stopping
there: the real epilogue follows, so it isn't `noreturn`. Oct 5: 182 lines, still only registers
(`len` in `ebp` zeroed and copied at the exits, 3 in `ebx`, the `pBytes[4]` reload).

## NetPlay::WaitForPlayersSync_5213E0 (WIP)

Ratio 0.903. Fills the sync check data (`sub_4DB2E0`, a new stub), sends it
(`Send_521E40`) plus a type-4 packet (`Send_521370`), then loops on `Receive_51F010` until
every other player has acked (type 2) and sent their sync data (type 1/2/5, checked by
`CompareRemotePlayers_4DB440`, also a new stub) or 20 s pass.

Everything matches except where the two final return blocks go. The original: after the
loop `test %bl,%bl; je <return true>`, then the `return false` block (which the
timeout check and the two `IndexOf` failures also jump to), then `return true` last.
Ours always puts `return true` first and the shared `return false` at the end.

Tried (all 0.903 or the plain `sete` version):
- `if (bTimedOut) return false; return true;` (VC6 turns it into `sete`).
- `if (bTimedOut) { failed: return false; } return true;` with the inner failures as
  `goto failed`.
- `if (!bTimedOut) goto succeeded; failed: return false; succeeded: return true;`
- `if (!bTimedOut) return true; failed: return false;`
- A `while (1)` with the exit test inside and `failed: return false;` at the end of the
  body (the trick that fixed `Receive_51F010`).

Also tried: a `char_type` return type (no change). Not tried: a result variable.

## NetPlay::ReceiveGameMessage_521890 (MATCH)

Oct 9: MATCH (168 -> 0). Three changes, found with the regalloc priority log:
- `Network_Unknown* pN2 = &field_758_n2;` in the receive path, passed to `IndexOf_520E30` and used for
  the sequence increment. Its live range (ebp) adds register pressure in the loop body, so `pPlayerIdx`,
  `pOut` and `startTime` get split, and the `timeGetTime` import address gets `edi` (168 -> 144).
- No `packetSeq` local: `((u8*)pData)[1]` written at each use (both `SeqDiff`s and `Add_5216E0`).
  The CSE temp stays in `eax`, where the local got spilled (144 -> 4).
- The increment is a static inline `NextSeq(Network_Unknown*, idx)`, called with `&field_758_n2`
  in the buffered path. This gives the `0x760(%esi,%eax)` operand order (4 -> 0).


The in-game message pump. It first drains buffered out-of-order packets (`sub_521770`, which
matches now),
otherwise reads new ones with `Receive_51F010`. Game packets (type 3) are compared with
the sender's and our own 8-bit sequence numbers (`SeqDiff`, an inline helper in NetPlay.cpp): old ones
are dropped, the next one is accepted (`ResolvePlayerInput_521820`, sequence++), anything later is
buffered (`Add_5216E0`). It stops on a message, `field_8F0` or after 500 ms, and stores
the time taken in `field_8F4_time_diff`.

Ratio 0.419 (0.284 before `SeqDiff` returned `diff - 0x100` directly). The logic lines up,
but our frame is 0x1C bytes instead of
0x18, so every stack offset differs. The original has six dwords: one holding the three
byte locals (`bGotMessage` 0x11, `bCheckBuffered` 0x12, `seq` 0x13), then pData,
senderId, the start time (also kept in `ebp`), recvId and the length. Ours keeps
`pType` in `ebp` and gives the start time its own slot.

Tried: declaring the byte locals together before the others (no change).

Oct 5 (240 lines): the original reloads `pPlayerIdx` into `edi` each iteration (ours hoists it into
`ebp`) and keeps the start time in `ebp`. Stack: pData 0x14, senderId 0x18, startTime 0x1C, recvId
0x20, dataLen 0x24.

## NetUi::EnumerateMaps_51BFA0 (WIP)

Finds `data\*.mmp`, reads each file's GMP/STY/SCR/description/player count, keeps
the maps whose files exist, and bubble-sorts them by description. Rewriting it from the
asm also fixed `Network_Enumerated_Map`: the description is a 260-char string at 0x30C
(there is no player count there), 0x410 is the .mmp file name and 0x514 the player count.
The old body's sort also swapped with element 0 instead of `[j]`.

Ratio 0.891 (0.480 before). Left:
- `this` is spilled to the slot at pre-push offset 8 in the original and 4 in ours: the
  original has the second loop's down counter at 4.
- The first loop's `map_count++` is a load before the `strcpy` plus `inc`/store after it
  in the original, and a single `incl` at the end in ours.

Tried for the second point: `for (; FindNextFileA(...); map_count++)` (no change),
`map_count++` before the `strcpy` (0.879), `strcpy((pIter++)->...)` (0.852).

## PedGroup::GroupAttackPed_4C9B60 (MATCHED)

**Matched (Oct 9).** `field_30 = 1; PedGroup* pOther = pPed->field_164_ped_group; if (!pOther)` at the top
(gives the entry `ebx` load), and the first loop's body written as an `if / else if (0x23 != objective) /
else if (IsLeaderCloseToTargetCar_4CAD40())` chain with the follow-pPed body (SetObjective2, target pPed,
SetPanicking) copied into both of the last two arms, SetPanicking also in the far arm. priolog: pPed and the
strength-reduced list cursor are live through the same loop blocks, so only their reference blocks count;
the cursor has two (loop head and latch), pPed one, so pPed was at -24 against the cursor's 0 and lost
`edi`. The second copy of the body adds a pPed reference block (pPed 2, cursor -10), and VC6 cross-jumps
the copies back into one block afterwards. The same change also fixed the leader tail (`mov 0x2C(%ebp),%eax`
instead of the merged `%ebp`). Side notes: a source `do {} while` loop (with an `if (i >= 0)` guard) is not
strength reduced at all (84); SetPanicking per arm alone 122 (gap 18).


Makes the members of this group follow `pPed` (objective 20), or pair them up with the
members of `pPed`'s group. The original never sets a return value (`char_type` return,
C4716 silenced). The bit-2 tests are `mov/shr $2/test $1`, which comes from an inline
returning the bit (`Ped::GetPanicking()`), not from `field_21C_bf.b2` directly (`test $4`).
The `or $4` and `field_14C` stores are `SetPanicking_403950` and `SetInternalTargetPed_403AE0`.

Ratio 0.724. Left: register allocation in the first loop. The original keeps `pPed` in
`edi` and spills the list pointer the loop walks to `pPed`'s arg slot. Ours keeps the list
pointer in `edi` and reads `pPed` from the stack.

Tried: `pMember` at function scope (no change); reading `pPed->field_164_ped_group` in
both branches instead of a shared `pOther` (no change); `s8 i` at function scope (no
change); no `pMember` local in the first loop, just `field_4_ped_list[i]->` (0.758). That
last one gives `pPed` `edi` but reloads the list entry every time.

Oct 5 (104 lines): `field_30 = 1` before the branch matches the prologue but the first loop still keeps
the list pointer in `edi` (122).

## PedGroup::CoordinateGroupCarEntry_4C9F00 (WIP)

When the leader is getting into a car, sends up to passenger-count members to the car
doors, picking a door with an inlined search over `gGroupMemberCarDoor_620838` (one variant for
`SWATVAN`/`bank_van`, which starts one door further on and also tries door 1). The rest
get `left_behind_by_leader_8`. Otherwise, handles the leader waiting for the farthest
member and updates `field_30`. The rest of the code matches instruction for instruction.

Ratio 0.861. Left: block order. The original lays out the van search (then-block) first,
with its door-0/door-1 fallback right after it, then the other search. We get the other
search first and the van's door-1 fallback at the very end.

Tried: `if (van) {...} else {...}` and the inverted `if (!van) {...} else {...}` (VC6
emits the same code for both); `switch` with the van cases first (0.837, `default` still
first). `Fix16 distance` at function scope instead of in its block fixed the frame size (the
original doesn't overlap it with the spilled `this`).

## RouteFinder::NoRefs_589210 (WIP)

Checks whether the tile one step from (x, y) in `direction` (1, 2, 4 or 8) is inside a
junction's bounds. For any other direction `dx`/`dy` stay uninitialised and the original
"loads" them from the `y` arg slot (C4701 silenced). The bounds check is an inline
`Junction::ContainsPoint(s16 x, s16 y)` (arguments evaluated right to left, so `y` first).

Ratio 0.923. Left: inside each case the original sets `dx` (`edx`) before `dy` (`ecx`).
Writing `dx = ...; dy = ...;` gives `dx` `ecx` and changes most of the function (0.385), so
the source has `dy` first and the two stores come out swapped.

Tried: swapping the declaration order (no change either way); locals instead of the
inline (same ratio).

## SpriteList::TakeClosestSprite_5A6EA0 (Object_3C.cpp, WIP)

Removes the list entry nearest to (x, y) and returns its sprite. The distance is
`Fix16::Max_44E540(Abs_negate_out_of_line(xd), Abs(yd))`: the original inlines the `y` abs
but calls `Negate_4086A0` for `x`. The `Max_44E540` result goes into a `distance`
declared before the loop, and `pPrev` is declared before `pClosest`/`pBeforeClosest` (both
needed for the registers).

Ratio 0.975. Left: `xd` is stored to its stack slot after the `y` load in the original,
before it in ours.

Tried: `yd` computed first (0.924); a `Sprite*` local for the entry (no change); `xd`/`yd`
declared before the loop (0.855); `yd` or both passed as temporaries (0.975 / 0.861).

## Map_0x370::AllBlocksInRectHaveSlopeBits_4E4820 (WIP)

Returns false if any block in a `Fix16_Rect` (rounded with `Round_To_Int_410BF0`, z from
`field_10_low_z.ToInt()`) has a slope type (`field_B & 3`) other than `slope_type`. Also
stores each block in `gBlockInfo0_6F5EB0`. The code is the same as the original's
apart from registers.

Ratio 0.614, almost all of it register rotation: the original keeps `pRect` in `edi` and
the inner `x` in `ebp`; ours has them the other way round. That also rotates the `al`/`cl`/`dl`
temps in the four cases.

Tried: 7 of the 24 orders of the four rounding statements (0.614 or 0.489); `x`/`y`
declared at function scope (no change).

## Police::TryCreateRoadblockAt_577370 (WIP)

Sets the roadblock guard type from the wanted level, finds the ground z at (x, y) and
creates the roadblock in the first free slot (type 3 for road types 1 and 2, else 2; the
second slot always uses 3).

Ratio 0.376. The main difference: the original builds the `y` argument of
`FindGroundZForCoord_4E5B60` inline (`and $0xFF; shl $0xE`) but `x` with a call to the
out-of-line `Fix16` constructor at 0x45C4E0 (`FromInt_45C4E0`), constructing straight into
the argument slot. Both constructors are inlined in our build, which moves every register
after that point. It looks like the "only the first call gets inlined" quirk, but here it
doesn't happen.

Tried: splitting the `FindGroundZ` call and `.ToUInt8()` into two statements (0.367);
`x` as `s32` so it uses `Fix16(s32)` (0.367).

Since then 113 -> 30 lines (implicit u8 -> Fix16 gives `FromInt_45C4E0`, separate case 3/4 bodies). Oct 5:
the two identical `r2.create(3)` calls should merge as in the original, but the argument is in `eax` in
one and `edx` in the other. 400 permuter iterations: nothing.

## Ped::sub_45EA00 (WIP)

Removes a ped that has been off screen for a while (`GetOffscreenCounter() > 30`, compared
unsigned). A group leader takes its whole group with it when all members are in cars or
far away. Other members leave the group. Then the ped is deallocated and bit 10 of
`field_21C` is cleared.

Ratio 0.619. Left: in the "all far away" branch the original keeps the first member in
`edi` across the counting loop (so it pushes `edi`) and keeps the counter in `cl` as well
as storing it to its slot each time round. Ours re-reads the member and does `incb` on the
slot. The locals also sit one dword lower (`bool` at 0xF and the counter at 0x10 in the
original).

Tried: one `u8 i` shared by all three loops (no change); separate block-scoped counters
declared counter first (no change).

## Frontend::DrawKeyHint_4B7E10 (WIP)

Draws one of 12 frontend key labels (`Find_5B5F90` keys, the last four prefixed with ": "),
with `DrawText_4B87A0` or, if `palette != 0xFFFF`, the paletted `DrawText_5D8A10`, and
returns `GetMaxTextWidth_5D8990`. It's a static `__stdcall` (5 args, no `this`), despite the
old note in `Frontend.cpp` saying it isn't static. Writing each case out in full gives the
original's shared `push key; jmp common` tails. The `Fix16` x/y arguments are built by the
out-of-line `Fix16(u16)` constructor in both our build and the original.

Ratio 0.981. Left: in both branches the original loads `text_xpos` before the `push ecx`
that reserves its argument slot, and we load it after.

Tried: `text_xpos` as `s32` with a `(u16)` cast at the calls (no change).

## Map_0x370::FindNearbyBlockOfType_4E4930 (WIP, was sub_4E4930)

Spirals out from (x, y) through the search globals `gSearchX_6F6164`/`6F6148`/`6F613C` until
`IsSearchBlockOfType_4E4AC0` finds a block of the type, then writes the position back.
Both are static `__stdcall` in the original (no `ecx` is set up for the call, and this
function takes 4 stack args). The switch cases are in source order 3, 2, 4, 1.

Ratio 0.816. Left: only the prologue. We load the `pY` argument into `edx` before the
pushes and use `eax`/`ecx` for the zero-extended bytes. The original uses `ecx`/`edx` and
loads `pY` from the stack after storing the first global.

Tried: declaring `step`/`direction` first; setting `step = 1` between the global stores
(no change either way).

## sound_obj::ProcessType3_CopRadioAndMusic_57DD50 (WIP)

Per-frame radio/music update: counts down the radio switch cooldown, runs police radio
messages (when not paused), and, if the player is in a car that isn't a train or wrecked,
picks or updates the radio emitter and switches the vocal stream. Otherwise it stores the
emitter position in the last car, frees the old emitter and resets the vocal stream.
`field_54F4`/`54F5`/`54F6` are `field_54F2[2..4]`.

Ratio 0.854, and all that's left is the "train or wrecked" check. The original calls
`IsTrainOrBoxcar_57F120`, then computes `field_74_damage == 32001` into `cl` with `sete`,
and only then tests `al` and `cl`. We branch on each one straight away.

Tried: `!a && !b`; `!(a || b)` and `a == false && b == false` with bool locals; `u8`
locals; the damage compare written inline or with `!=`; `!(a | b)` (0.661); the damage
check before the call (0.641); a file-local inline helper returning `a || b`. None
of them produce the `sete`.

## Map_0x370::GetZoneOfTypeNearestCentre_4DF3E0 (WIP, was STUB)

Returns the zone of `zone_type` whose centre is nearest (max-abs distance) to the block
`(xpos, ypos)`, starting from `kFp255_6F5B8C` (255.0). Ratio 0.644.

The distance is computed in plain registers: `(w & 0xFE) << 13` is `(w >> 1) << 14`
folded into one shift, which VC6 only produces when the shifts are in one integer
expression. Going through `Fix16(u8)`/`Fix16(s32)` (any cast, initializer list or `*
16384` constructor) gives `shr $1; shl $0xE`, and `Fix16::MaxAbsDistance_42A6B0`/`Max`
take references, so they spill to the stack (`lea`), unlike the original. So the body
uses `s32` maths: `(xpos << 14) - ((w >> 1) << 14) - (x << 14)` (VC6 reassociates
`a - (x + w/2)` to the same thing).

Still different: the prologue loads the global before `mov %ecx,%edi` (original after),
the loop counter is pushed from `edx` (original `eax`), the zone type byte is loaded
after `mov %eax,%esi` (original before), and the x part uses `and $0xFFFFFFFE,%ecx`
where the original copies to `eax` and uses `and $0xFE,%al` (the y part matches).
The `cmp` for the max uses the `diff_y` register rather than a separate result register.

Tried: `Fix16` locals + `Fix16::Abs` + ternary (0.533, spills), `dist = |dy|; if (|dx| >
dist) dist = |dx|` (0.644, best), the `x + w/2` grouping (same code).

## Trailer::GetHitchPosition_407BD0 (WIP, was STUB)

Returns `gTrailerHitchOffset_66AAC8` rotated by the cab's `field_58_theta`, plus the
cab's `get_cp1_40B560()`, as a `Fix16_Point` by value (hidden pointer, `ret $4`).
`RotateByAngle_40F6B0` is right: the original inlines the x line (`imul`/`__allshr`, `add`)
and calls `Multiply_408680`/`Negate_4086A0`/`Add_408660` for the y line.

The tail is the problem. The original adds the returned point field by field through
the pointer `get_cp1_40B560` returned (`mov (%eax),%edi; add`), with no calls. Ours:

- `return offset + cp1;` calls `Fix16_Point::operator+` out of line (0.476, kept).
- `offset += cp1; return offset;` (POD `operator+=`) inlines the tail but then the
  rotation's first `Multiply`/`+` stop being inlined (0.319).
- A named `cp1` local with `offset.x += cp1.x` (0.294), or with a static inline helper
  that adds `mValue`s (0.319): same effect.
- A named `cp1` local with `offset.x.mValue += cp1.x.mValue` (no inline call at all):
  rotation inlined again, tail close (0.458).

So every extra inline expansion in the tail pushes VC6 past an inlining limit for the
rotation. The original probably spends one fewer inline expansion somewhere else.

## Particle_4C::UpdateAttachedEmitter_state_9_10_53B670 (WIP, was STUB)

**Matched (Oct 7).** The 9.6f version shows the shape: `PolarToCartesian_41FC20(field_28_pSprite->field_0 + jitter,
radius, ...)`, the sum an `operator+` temporary passed straight in (no named `angle`). That gives the original's 0x12
slot. Then `Fix16 radius; radius = ...;` (assigned) instead of initialised: 8 more caller size units, which
`inlsim.py --scan` showed is what PolarToCartesian's first `operator*` needs to stay inline. The notes below are
from before.

Smoke/flame particle attached to a ped sprite (`field_28_pSprite`, type `ped_3`). State 9
sets sprite id `+3` and spawns a cigarette puff; otherwise it offsets the particle by a
polar vector (`FromPolar_41E210`) chosen by `field_2C_counter` (>= 60, 41..59 with a
random jitter, <= 40). Ratio 0.817.

What got it there:
- No null check on `field_8_char_b4_ptr`: test the sprite type and read the pointer, not
  `AsCharB4_40FEA0()`.
- The original calls `Ang16::Normalize_406C20` for both normalisations: build the angle with
  `Ang16(s32)` (no inline `Normalize`) and call `Normalize_406C20()` explicitly.
- `kFpOne1024th_6FD540 * kFpThree_6FD4A8` (operand order picks the load order), and
  `kFP16One_6FD4A0 * kFpOne1024th_6FD540` in the `<= 40` case.
- `zpos += kFpPoint04_6FD470` written in both the 41..59 and the `<= 40` blocks (0.695 -> 0.817);
  written once after them VC6 lays the tail out differently.

Still different:
- Stack slots: the original has the angle at `0x12(%esp)` (upper half of a dword) and
  `zpos` at `0x14`, ours has `zpos` at `0x10` and the angle at `0x14`. Moving the
  `zpos`/`offset` declarations didn't change it.
- `angle = sprite->field_0 + angle` is `add mem,%dx; mov %dx,mem` in the original, ours
  folds it into `add %dx,mem` (tried `rValue +=`, `rValue = a + b`, `angle = Ang16(a + b)`).
  A second named `Ang16` gets the right instructions but its own slot (0.667).
- The `<= 40` block copies the `zpos` add instead of jumping into the 41..59 block's copy;
  ours schedules the `zpos` load before the flags store, so the tails differ.
- Oct 5 (61): the original puts `field_0 + angle` into a new `Ang16` that shares `angle`'s slot; the
  `zpos +=` cross-jump is still missing.

Oct 5: 61 lines, still the angle add (load-add-store in the original, add to memory in ours).

## TagGameHudUpdate_4DADA0 (WIP, was STUB)

Network tag game clock: counts frames to seconds to minutes, ends the game with `g_over`
when time runs out, and flashes the HUD timer (pager) in the last seconds of each 5 minute
block and near the limit `dword_67ED24`. The minute/second globals had to become `s32`
(`jns`, `idiv`), no other function changed. Ratio 0.710.

What helped:
- `s32 rem = minutes % 5;` before the condition: the original does the `idiv` before
  testing `minutes == 0`.
- `(rem == 4 && s >= 50) || (rem == 0 && s == 0)`: VC6 threads the `rem == 4` failure past
  the `rem == 0` test itself, like the original. The ternary `rem == 4 ? s >= 50 : ...`
  gives `setge` (0.612).
- Negating the whole condition so the "not flashing" block comes first (0.647 -> 0.710).

Still different: the original lays out the first-flash path (`if (!gNetTimerFlashing_6F59C0)`) right after
the condition, then the "not flashing" block and the shared pager-clear return, then the
rest of the flash code. Ours puts the whole flash block after the not-flashing one. Also
`test $1,%dl` vs ours `test %dl,%bl` (VC6 reuses the `bShow = 1` register). Tried: the
clear code written in both branches (0.518), the flash's tail moved after the if/else with an
early `return` in the else (0.664), `% 2 == 0` (0.550).

Oct 5 (54 lines): merging the clear and return tails into one form scored 209.

Oct 9 (score 6, quick_score): the layout now matches. All that is left is `test $1,%dl` (ours
`test %dl,%bl`). ralog shows an int constant-1 colour range (k=0x100D, prio 1) that coalesces with
bShow in `ebx`. It exists only because of the `gNetTimerFlashing_6F59C0 = 1` store: storing 2 removes it and gives
`test $1`. Its priority doesn't matter (pushed to -6 with dummy blocks, still `ebx`). The original
keeps `mov %bl,gNetTimerFlashing_6F59C0` but tests with an immediate, so its range covers the bShow def and the
store but not the `& 1`. 9.6f (0x462530, VC7) has exactly the same code. Tried with no change
(still 6): `!(..&1)`, `& 1u`, `(u8)`/`(bool)` casts on the test, `(u32)q % 2`, an inline
`BlinkPhase()` returning bool/s32/u8, the store written as `= bShow`/`= true`/`++`/`= !byte`, the
global as bool/char/s8, bShow as u8/char, `bool bShow = cond`, `else if (x > 0)` with an outer
`if (bShow)`, `bShow && x > 0`. Worse: a separate bVisible (22), `& 1) != 1` (24), store before the
59 store (10), bShow = true after the inner if (148), bShow = true initially with else false (59).
Permuter 1500: only a bogus `(s16)gNetTimerBlinkCounter_6F5B74 > 0` (4). Next step: opdump the constant range's
references (needs a private build of `Scripts/regalloc/opdump.py`).

## RouteFinder::ShowJunctionIds_588620 (WIP, was STUB)

Debug overlay: for each junction (1..544) with a non-zero `field_C_min_x` that the view
camera can see, projects its corner to the screen and draws its index with `%d`. Ratio 0.349.

The projection is the `Camera::WorldToScreen_40CFC0` formula with this TU's copies of the
constants (`kFpOne_6FFC7C / (u + kFpEight_6FFC9C)`). Written out in the function, VC6
inlines every `Fix16` operator (0.259). Moved into a `static inline` helper, VC6 inlines
only the first multiply and calls `Multiply_408680`/`Add_408660`/`Subtract_436A00` for the
rest, as the original does (0.349). So the original most likely called an inline
projection helper (see `matching_quirks.md`).

Still different:
- The original calls an out-of-line `Fix16(u8)` (`0x45C4E0`) for the x argument of
  `IsPointInBoundaries_58CF10`, ours inlines both.
- VC6 adds a count-down register for the loop (`movl $0x220`), the original only has the
  `u16` index compared with `0x221`.
- Stack slots for the saved x/y bytes and the frame size (0x40 vs 0x3C).

## FrameProfiler::DrawProfileHistory_4FFD90 (WIP, was STUB)

Draws the profiler history as 1 pixel wide bars (5 per sample) at the bottom right of
the screen. The 5th bar reads `field_758_input_history` again, not `field_8E8_audio_history` (a bug in the
original). Now `void`, nothing reads a result. Ratio 0.831.

The bar is an inline helper `DrawProfileBar(x, value, colour)` (0.708 written out, 0.831
as a helper). The remaining diff is in the x87 code for `left = 630.0f - x`: the original
does `fildl x; flds 630.0; fsub %st(1),%st` and later pops the unused `x` with
`fstp %st(0)`, ours folds it into `fsubrs`. Tried: an `f32` parameter (0.812),
`630.0f - x` written twice with no `left` local (0.812).

**MATCH.** `f32 fx = x; left = 630.0f - fx; right = 630.0f - fx + 1.0f;`: the kept `x` is the
second use of `fx`, folded away by CSE (see matching_quirks.md, x87 code). The clamp is
`count = field_A7C_count < 100 ? field_A7C_count : 100`: with `if (count >= 100)` the `jl` skips the
`count` reload, the ternary makes it land on it.

## Functions without target asm

These are called by stubs worked on above but have no entry in the target asm dump,
because they weren't in the source when it was made. They now have `STUB_FUNC` markers,
so the next "Dump target asm" run will include them:

- `ConvertCycleCount_5BEED0` (SpriteRenderer.cpp): converts a cycle count for `DebugDrawProfiling_4FF250`. The
  body is a guess.
- `Net_4DA9B0` (winmain.cpp, 64 bytes, `__stdcall` with 3 arguments): called by the matched
  `Net_4DA9F0` to re-send an earlier frame's inputs to one player. Empty for now.
- `ScriptManager::SetGeneratorTypeForCar_511A70(s32 car_model, SCR_CMD_HEADER*)`: a guessed STUB, called from `CarThreadTriggers::CheckThreadTrigger_5C8780`.

## sound_obj::ChooseRadioEmitterForVehicle_57E6C0 (WIP, was STUB)

Picks the radio emitter for the player's car: service vehicles get none (101), cars with
`field_B0` use that station, a few models have a fixed station (status 5..11 through
`FindEmitterByStation_57F050`), and if that one is too quiet a random rule picks another.
Now `void` (the caller ignores the result). Ratio 0.724.

Notes:
- The model switch has no `default` code: the emitter local is left uninitialised and
  still passed to `ComputeRadioEmitterVolume_57EB90`. The `127 -> 0` fix-up is inside each
  case (VC6 merges the tails after the `push`).
- `if (volume < 50) { switch } else { store }` puts the store block at the end like the
  original (0.689 -> 0.724).
- `field_544C[i + 1].field_8` is read as `u32` status and `u16` `field_8`, like
  `FindEmitterByStation_57F050`; the struct there is still wrong.

Still different:
- On the `default` path ours reloads the emitter byte from its stack slot (`jmp; mov
  0xC(%esp),%bl`), the original just uses `bl`. A separate loop counter instead of reusing
  the emitter variable made no difference.
- The search loops end with `jb top` in ours; the original has `jae <shared return>;
  jmp top` and the "found" block right after case 0's loop (case 1 jumps back to it).

## Sprite::ShowId_59EB30 (WIP, was STUB)

Debug ids drawn at a sprite's screen position: car ids, ped ids and `model:id` for objects.
Ratio 0.333 (low because of register allocation; the instruction sequence is mostly
right).

- The car block uses the inline helper `DrawTextScaled_4BA2C0` (moved above this function). Its font
  parameter must be `u16` (stored with `mov %dx`), and it computes `scale_y` first and
  `x * scale` inside the `DrawText_5D8A10` argument list: then VC6 inlines the y multiply
  (`imull (%esi)`) and calls `Multiply_408680` for x after pushing the other arguments,
  like the original.
- The ped and object blocks call `DrawText_5D8A10` directly with `xpos * scale`; the
  original uses `__allmul` there (both operands widened), which is what VC6 produces
  for this form.
- The screen size globals are converted as unsigned (`fildll` with a zero high dword):
  `(f32)(u32)window_width_706630`.

Still different: the original keeps the object pointer in `ebx` and a zero in `ebp`, and
does the `<< 14` right after each `__ftol`. Ours keeps a zero in `ebx` for the whole
function, reloads the car pointer from `this`, and delays the shifts. The three
`DrawText_5D8A10` calls also get tail merged in ours.

## PoliceCrew::TryDespawnFinishedCrew_571540 (WIP, was STUB)

Shut-down for a crew with a car (`EmergencyCrew::field_24 == 2`): same shape as the matched
`TryDespawnOffscreenCrew_571350`, with the car's `field_76_last_seen_timer > 200` checks and the despawn state
set to 4. Returns nothing (now `void`). Ratio 0.867.

The code is identical apart from three `je`s in the "car, no ped" branch: the original jumps
to the `field_2C = 1` tail right after the `if`, ours to the identical tail of the last block
in the function, which makes them near jumps (12 bytes longer). Tried: `field_2C = 1` in
both branches (0.812), an explicit `return` after it (no change).

## PoliceCrew::TryDespawnInCarCrew_571A30 (WIP, was STUB)

Shut-down for the other crew kinds. If the player is driving, the crew either gets back
into its car (group members flagged `field_238 = 3`) or, once everyone is ready, leaves
and despawns; otherwise like `TryDespawnOffscreenCrew_571350`, with `field_7C_ped_type == 2` cars kept. Now
`void`. Ratio 0.748.

- `gCurrentCrewPed_6FEDDC == pCar->field_54_driver` (the global on the left) gives the original's
  `cmp 0x54(%eax),%ecx`.

Still different:
- The original keeps the `field_28 = 5; field_2C = 1` return block right after the first
  group path and the other paths jump back to it; ours puts the shared copy elsewhere.
- In the first member loop the original does `inc %dl` and the store before reading
  `field_4_ped_list[i]` (same loop as `TryDespawnOffscreenCrew_571350` otherwise). Rewriting it as a `while`
  with `u8 idx = i++` made it worse (0.655).

## PoliceCrew::HandleChaseInCarObjective_575310 (WIP, was STUB)

Crew state handler when it has caught up with the criminal: on foot the player ped gets
objective 27 once close enough, in a car it depends on the car's `CarChaseTask` path
kind (`field_C`: 15 ends the chase, 0/1/2/14 keep going, others set `field_78`). Ratio 0.382
(mostly stack slot and register differences).

- The four positions are loaded before the `field_168_game_object` test in the original,
  so they are locals (player y/x first, then the criminal's).
- The distance uses the out-of-line `Abs_436A50`/`Max_44E540` in the on-foot branch and
  `Abs_negate_out_of_line` + `Max_44E540` in the car branch.

Still different: the frame is 0x20 vs 0x14 (the original keeps the max result in `eax`
and never stores `dist`), and the criminal's x/y go to the other registers. Writing the
`Max` call inside the `if` made VC6 evaluate the threshold first (0.345).

## Weapon::fire_truck_gun_5E0E70 (WIP, was STUB)

Fire truck water cannon: gun sprite (model 114) angle plus `kAng180_706DFA`, muzzle offset
`kFpSevenThirtySeconds_706CDC` rotated by it plus the car offset `kFpOneEighth_706CD8` rotated by the car angle,
then the spray particle (`field_4 == 0`) or bullet 199. Ratio 0.375.

The structure is right; the difference is inlining. In the original both
`RotateByAngle_40F6B0` expansions call `Multiply_408680`/`Add_408660` out of line, and only
the first rotation's `-x_old` is folded (inline `Negate`, known 0); the second calls
`Negate_4086A0`. Ours inlines the first rotation's x line like the other Weapon car
guns. Not tried yet: writing the rotations with explicit `Multiply_408680` calls.

Oct 5 (10 lines): an `operator+` shape like `fire_truck_flamethrower_5E0B10` matches the start, but past
the budget it calls the unnamed `Ang16::Normalize` copy.

## AmbulanceService::ProcessPatientQueue_4FA500 (WIP, was STUB)

- 0.986 after cpp_permuter (scope_block): everything from the `x/y/z` locals to the new-task code went into its own `{ }` block, and `1 == field_18` / `get_cam_y()` were applied.

Takes the next patient off the queue: dead/invalid ones are re-queued, then it finds a
road tile near the patient and either hands the patient to an active ambulance that is
close enough (`kFpEight_6F6FC0`) or starts a new paramedic crew. Ratio 0.867.

- `if (f28 != 6) { if (f28 == 5) ... }` as two tests, like the original.
- The distance is `Max_44E540(Abs_negate_out_of_line(dx), Abs_negate_out_of_line(dy))`
  (out-of-line `Negate_4086A0` and `Max_44E540`).

Still different: the scheduling of the `dx`/`dy` loads (the original loads the ped's y before
`field_1`, ours after) and of the `lea`s around the two `Negate_4086A0` calls; named
`abs_dy`/`abs_dx` locals gave the same code. Ours is 1 byte longer.

## ParticleManager::EmitElectricArcParticle (0x540320, WIP, was STUB)

Spawns one state 37 particle at a random angle (the first `get_int_4F7AE0(3)` result is
unused in the original too). Ratio 0.456; everything up to the rotation matches.

The rotation is where it differs: the original inlines `y * sin` in the x line, keeps a
stack copy of `x_old`, and calls `Negate_4086A0`. Ours calls `Multiply_408680` for all four
products and inlines the negate (and the frame is 4 bytes smaller). Same inlining-budget
problem as `Trailer::GetHitchPosition_407BD0` and `Weapon::fire_truck_gun_5E0E70`; the matched
`EmitBloodBurst`/`EmitWaterSplash` siblings are still WIP for probably the same reason.

Oct 5: 20 lines. The rng/word multiply operands sit in `eax`/`ecx` swapped: the original moves the rng
result into `ecx` before loading `kAng1_6FD5CC` into `eax`.

## Map_0x370::CloneColumnWithoutBlock_4E8370 (WIP, was STUB)

Removes block `z` from a map column for `RemoveBlock_4E8940`: either into a new copy of
the column (original map columns) or in place (columns added at run time), dropping the
blocks above (`do_drop`) or leaving a hole. Returns the column index or -1. Ratio 0.342.

- Using a `u16** pColumns = field_0_pDmap->field_40008_pColumn;` local for both the old and
  the new column, and the column's `field_0_height` directly instead of a `u8 height`
  local, keeps the column base in a register like the original (0.245 -> 0.342).

Oct 5: 392 -> 104 lines, with the prologue and frame matching: `s32 height` instead of `u8` (no
extra slot), `offset` declared first, no `pColumns` local, the `pNew`/`field_360` updates written in
each `do_drop` branch.

Still different: the loop bound `h - off` loads `off` first in the original, and the `do_drop` test
is `cmpb mem` there vs ours `mov al; test al`. 600 permuter iterations: nothing (`remove_stmt` "won"
by deleting `field_0_height--`, rejected).

Oct 9 (agent map, still 8): the 9.6f build (VC7, 0x463C30) also has `mov 0x360; mov 0x1C; lea` *before*
`mov 0x20(%esp),%al; test`, and VC7 head-merges more there (`dec %ebp` and the first two `pNew` stores
of the inner arms too), so the arms-assign shape is right for VC7; it just doesn't tell how VC6 gets
the order. New forms, all from the current source: `pFirst` computed before the `if` and copied into
`pNew` in each arm (328); `pNew` before the `if` from `field_360_column_words` with `new_idx` in the
arms (298); `new_idx` before and `pNew` from a re-read of `field_360_column_words` in the arms (44, the
same `cmpb` as the `new_idx`-before form); a redundant pre-`if` copy of both assignments with the arm
copies kept (8: the pre-`if` copy is dead and removed). From the fully hoisted form (323): no
`new_height` reference (328), `goto` to the in-place part (490), `new_idx` at function scope or
initialised at its declaration (323), `offset` assigned on its own line (381), an explicit `else` around
the in-place part (323). The hoisted form gives `offset` priority 14 (fails, split) and `column_idx` 9,
so `column_idx` takes `ecx`; in the arm form `offset` is 28 (ecx) and `column_idx` -7 (eax).
Oct 10 (agent map7, still 8): in the hoisted form `offset`'s middle piece (prio 8) takes `eax` across the
`do_drop` test, so the memory-compare split loads `cl`, and `column_idx` (prio 9) finds `eax` disallowed
(loop temps of prio 47/40/24/12 took it; in the arm form the same temps avoid `eax` because of a weight-1
`eax` preference of an interfering uncoloured range). Hoisted-form variants, all 323 or worse: `offset`
assigned before the test (381), the two range tests split (371), `(s32)column_idx` (323), `u8 offset`
(438), `u8 height` (417), `u32 new_idx` (323), `pNew = pColumn - column_idx + new_idx` (414), four
declaration orders (323). Permuter from the hoisted form (1200 iterations) only finds the arm form.

## Garage::ParkCarAtDoor_534700 (MATCH, was STUB)

Sets up a PARK command: stores the car and door, picks a half size from the car sprite's
height, and builds the parking rectangle (`field_18..field_24`) and target point
(`field_30`/`field_34`, now `Fix16`) for the door's face (1..4), with an extra
`kFpOne_6FD124` margin for double doors. Returns `field_3E` (the caller ignores it).

Matched (116 -> 0) with two changes:
- **Term order in the y sums.** Every y argument with the half size and a constant is written
  half size first: `Fix16(y) + w1 + kFpOne_6FD124`, `Fix16(y) + w1 + kFpTwo_6FD128`,
  `Fix16(y) - w1 - kFpOne_6FD124` (the x sums keep `Fix16(x) + kFpOne_6FD124 + w2`). VC6
  reassociates the sums, and the source order decides which operand comes first and so whether
  the result reuses the constant's register or gets a new pick (`lea`). That moves the y sum
  before the x sum and stops the double/single door tails from cross-jumping differently.
  Found with a greedy search over the orders of all 13 three-term sums (`(a + b) + c`,
  `a + (b + c)`, all permutations): 92 -> 12.
- **`if (GetH() > one) return true; return false;`** in the file-local copy of
  `IsLongerThanOneBlock_447ED0` instead of the `? true : false` ternary (12 -> 0). The ternary keeps
  `kFpOne_6FD124` in `edi` (22), and reading `field_4_height` directly gives `setg %dl` (12).

## SpawnCabAndTrailerHelper_408370 (WIP, was STUB)

- 0.226. Added global `gTrailerCabOffset_66AAE0` (Fix16_Point). The logic is three `RotateByAngle_40F6B0`
  rotations (hitch by rot, the cab offset by rot, negate it, then by uknown_rot), two `Fix16_Point +` and an
  `atan2_fixed_405320(-off.y, -off.x)`.
- Our out-of-line call sequence matches the target except:
  - Target inlines the first `Fix16 +` (the x of rotation 1). That keeps the first product in edi, so there is
    an extra `push edi` and the frame is 0x3C instead of 0x40. We never inline any `+` inside RotateByAngle.
  - Target calls `Negate_4086A0` twice for the offset negation. Ours inlines `-x`/`-y` when written at
    function level. `= -offset` (Point operator-) gives a call to 40ACB0 instead, and
    `= Fix16_Point(-x, -y)` calls the POD ctor.
- Writing rotation 1 by hand inlines everything (0.04).

## sound_obj::HandleVocalStreamSwitching_57DF10 (WIP, was STUB)

- 0.543. The `a2` param is unused. The station voc index ternary must be written as an if/else of two
  `PlayVocal_58E510` calls. VC6 then tail-merges the call and pushes `bFast` / the immediate `101` directly
  (0.28 → 0.48). The `field_14 * 1000 / field_8` needs a `(u32)` cast for `div`.
- Two bools are zeroed at entry (al/cl): `bFast` (reused for `field_54FC_main_variant == 1`) and `bStationChanged`, both
  set to true when `field_54F7[1] != field_54F7[0]`. The target then jump-threads: on `field_5500_prev_main_variant != field_54FC_main_variant`
  it tests al and jumps straight to the station-restart block.
- Remaining: target block layout is [equal → test cl → update | station block] then [test al → station | mode
  block]. Tried `if (changed) … else if (!=) …`, `(== && changed) || (!= && fast)`, and a nested form; all ≤ 0.543.
  Target also keeps `bFast` spilled to the stack (reloads it before `push`), while ours keeps it in bl.
- 294 -> 108 (quick_score). Found with a patched C2 that also logs FlowOpts' `jmp L` vs fall-through matcher
  (0x1072fa19, hook at 0x1072fac2): in the old shape the first block's `return` after `if (len>0) {...} else
  {Close}` was matched backwards against the station code that falls into the exit (13 instructions through
  the Close and the then-jump), so the station copy was kept. With the first block as `if (length <= 0)
  { Close; return; } ... Update(); return;` its success `return` is in the exit label's list instead, and
  since the rest is an if/else chain with no `return` (its jumps to the function end come after the
  returns in the list, in creation order), it is P0 and the !changed Update, the mode and station tails all
  merge into it as in the original. Returns and codegen-retargeted then-jumps are inserted at the head of the
  exit list, plain jumps to the function end are appended.
- Left: the station block is written twice (`if (bStationChanged) {STATION} else {Update}` on the `==` path,
  `else if (!bFast) {MODE} else {STATION}`). The copies only merge from the speed-doubling block on: the
  list matcher stops at a label that has other predecessors (the `if (bFastForward)` skip label). The
  original's layout fits one station block after the mode block (top1 shape) with the `!changed` Update
  out of line (`je Update; jmp STATION`, then dupB's first loop moves the station head up). `do {} while (0)`
  with `break`s gives the `je Update; jmp STATION` and keeps the first block as P0 (223), but also puts the
  mode block out of line (`je MODE`); `goto done`, `goto` into the second copy, `?:` and `&&`/`||` chains
  (t3..t14 shapes in the brute force) are all worse.

## Frontend::LoadMapFilenamesFromSvg_4B4EC0 (MATCH, was STUB)

- Reads the plyslot svg header and checks its map/sty/scr names against `"data\\" + field_C9E8_blocks[main][bonus]`.
  Then it passes them to gLucid_hamilton. Retyped `SaveSlotInfo` 0..0x4A as three `char[25]` names.
- Every instruction matched at 0.867 except the frame size. The block-scoped `plySlotIdx` and `len` made it 1.0
  (see matching_quirks.md, "Stack slot sharing needs block scopes").

## Start_NetworkGame_5E5A30 (WIP, was STUB)

- 0.429. Added `gNetworkGameSettings_707098` (NetworkGameSettings). It overlaps the existing `gNetworkGameSpeed_7071A0` /
  `gNetworkPolice_7071B0` in Game.cpp (game_speed / police_on fields).
- The registry part reads `UseProtocol` (GUID) and `UseConnection` (a `Network_Buffer` buffer via
  `operator new`), and `ModemNumber` when `gNetPlay.field_4` is set. Then it runs `NetUi` UI →
  `CopyGameSettings`, the map/sty/scr names, and `SetMultiplayerParams`.
- Remaining 1: every `return 0` in the target is `xor al,al; jmp <shared epilogue>`, while ours duplicates the
  EH epilogue at each return. Wrapping in `if (bStartNetworkGame)` or moving the registry part into a
  `static inline` helper did not change it.
- Remaining 2: target frame is 4 bytes bigger. There is an unused dword between the GUID (0x10) and the
  `data\%s` path buffer (0x24).

## CarThreadTriggers::CheckThreadTrigger_5C8780 (MATCH, was STUB)

- **Matched (70 -> 0).** Case 7 is written out in full (as 9.6f has it), and case 4's id compare gets an
  `else { break; }`. Found with the cross-jump logger (plus a hook printing the match length and the cost sum
  of `0x1073049c`): case 7's tail matches case 6's ped body for 21 instructions, but the cost sum of its first
  instructions is exactly 20 (3+3+2+6+2+4) and the merge needs > 20. It only merges when case 6's jump already
  carries a total from an earlier merge into it. In the original that is case 4's tail (sum 23), so case 4's
  jump must come before case 7's in the predecessor list, and after case 3's ped else-skip (which must still
  fail with total 0). `--rank 149:0,80:1,57:2` gave 0. The `else { break; }` turns case 4's success jump into an
  else-skip, and those are re-added to the tail's list late in layout order, which gives that list order.
  `if (id != id) break; state = 0;` does not (104).

- 0.431. Now `void` (callers ignore the result). `CarThreadTrigger::field_C` is now `s32` (it's a 2/3 action code).
  Added `kZero_705DD8`, a local `Car_18_Cmd` struct (the idx fields at 8/0x10/0x24) and the
  `SetGeneratorTypeForCar_511A70` stub.
- It is an 8-case switch on the touch-point type (car / ped / driver / stopped ped id checks). Then
  `field_C` 2 starts a thread (`SpawnThread_5120C0`) and 3 calls `SetGeneratorTypeForCar_511A70` + `FreeTrigger_5C8680`.
- In case 4 (cmd types 0xD4/0xD6/else) each branch must have its own full `GetBasePointer` + id compare.
  VC6 then tail-merges the compare into the case 6/7 code as the target does (0.36 → 0.43).
- Remaining: register/scheduling differences in most cases. Our case 3 car branch is tail-merged into case 5,
  and the target keeps them separate. The target also sets edi = pSprite on the "no match" paths, an
  uninitialised `pCar` coalesced with the param.

## sound_obj::ProcessOtherObjects_41F520 (WIP, was STUB)

- 0.854. A switch on the object model (map obj 5, explosion 113 with a nested switch on its
  `field_10_type`, rocket 128, conveyor 139, phones, skids 185..191, fire 197). It sets
  sample idx / volume / distances / loop, then one shared `CalculateDistance` + `VolCalc` + sample fill.
  Added `gExplosionSound_Unused_61A6CC` / `gExplosionSound_Unused_61A6D0` (stored by the explosion 18/19/20 cases).
- The phone rate displacement is `((u32)a2 * 8) % 760`: it really uses the `Sound_Params` pointer.
- Case bodies are laid out in source order. Ordering the outer cases as the target lays them out took it
  from 0.24 → 0.75, and `cpp_permuter -m exhaustive -p reorder_cases` on the inner switch → 0.854.
- A random permuter run got further by deleting `sample_index = 1;` from a branch (remove_stmt). That
  changes behaviour, so it was rejected.
- Oct 5: 68 -> 46 lines. Left: the case-18 else (`samp`, `bLoop = 0`, `vol`) should jump into case 19's
  else at `sample_index = 1`; ours cross-jumps only when the tail includes `bLoop = 0`. Also the case 13/14
  store order and a register in the sample fill. All 24 orders tried.

## RouteFinder::NoRefs_589210 (MATCH, was WIP)

- Matched by cpp_permuter in two steps. A random run reordered the case assignments and cast
  `(s16)dx` (0.923 → 0.981). Then `-m exhaustive -p reorder_saves,move_stmt,local_type,cast_operand --depth 2`
  found `s16 dx` plus `dx = 0;` before `dy = -1;` in case 1. Either change alone was worse (0.385).

## DMA_Video_LoadDll_5EB970 (WIP, was STUB)

- 0.198. The frame is 0xF8 = `Text[120]` + `Buffer[128]`, so both buffers are declared at function scope rather than inside the macro's error block. That fixed the stack size.
- What's left: each `GetProcAddress` failure block in the original jumps (`jmp`) into the identical tail of another block. VC6 is cross-jumping tails that end in `ret`.
  - With `/O2` our build keeps every block separate.
  - `/O1`, `/Os` and `/Ogs` add an ebp frame and merge every block into one path, so they're no better.
  - The other `/O2` variants we tried change nothing (`/Ox`, `/Oy-`, `/Gy`, `/GX-`, `/Ob0`).
- It may come from a library shared with other tools (the level editor?) and built with a different compiler version. gbh_graphics.cpp has the same loader macro and builds with `/Od /ZI`.

## Particle_4C::UpdateDirectedBurst_state_13_14_36_539480 (WIP, was STUB)

- 0.420 on the first write-up. It follows `field_40_pUnknown`'s object for speed and angle, rotates `(0, speed)` by `field_24_angle` and adds rng jitter (`Fix16(get_int(3) - 1) / 50`). It moves only inside the map bounds.
- In the original, all three `return true` paths share one return block; ours duplicates it each time. The original frame is also 16 bytes bigger.
- Its `x` multiply and the `-old_x` negate call `Multiply_408680` / `Negate_4086A0`, while the `y * sin` multiply is inline. That looks like the inline budget running out.

## Particle_4C::UpdateDirectedBurstSweep_state_4_539040 (WIP, was STUB)

- 0.455. This is `539480` with different constants: z offset `kFpPoint01_6FD45C`, speed `kFpPoint3_6FD2F4`, jitter `/ 30`. It also has an extra `ApplyScaleToDimensions_59E4C0(1 + sub_state * kFpPoint1_6FD2E8, 0)`.
- Both functions got their shared `return true` block by nesting the success path under `if (sub_state != 16 && counter != 0) { ... if (zpos < limit) { ...; return 0; } } return true;`. With early returns, each failure check got its own epilogue.
- What's left in both: ebp vs edi as the zero register, and the original frame is 0x10 bytes bigger.

## Map_0x370::FindNearbyBlockOfType_4E4930 (MATCH, was WIP)

- Found by moving declarations around:
  - `step` must be declared before `direction`, and both before the three coordinate stores.
  - That order makes VC6 put `mov $1,%esi` before `mov $3,%eax`.
- The permuter's depth 2 run got it to 0.984 with `direction` first. Trying the other orders by hand found the rest.

## Particle_4C::UpdateCircularBurst_state_5_539890 (WIP, was STUB)

- 0.381 on the first write-up. Same frame as `5384C0`, with these differences:
  - `field_20` is reset to `kFP16Zero_6FD49C` after the follow block on every path.
  - There is no x offset; `off_y = -kFpPoint01_6FD45C` always.
  - Cases 6 and 7 take x/y/z from the followed sprite.
  - `default` uses `field_20 / kFP16Two_6FD4A4` (inline `__allshl` / `__alldiv`). On `rng(7) == 4` it spawns a smoke particle through `ParticleManager::New_53E3C0(0, ...)` with `SetType_4206F0(8)`.
- The original keeps the jitter flag in `bl` and returns `bl` (still 1) from the first early return. Writing `return bJitter;` there made no difference.
- Oct 5: 71 -> 8 lines. Case 4 dropped a redundant store, so VC6 merges it into case 5. Left: only the
  position of the `dir.x = 0` store (the original's is after the call in the shared tail); `dir.x = 0` after
  `set_id` in both 4 and 5 schedules case 4's tail differently and loses the cross-jump (71).

## Particle_4C::UpdateObjectBeamLink_state_38_538AC0 (MATCH, was STUB)

- 0.147, but the structure is right:
  - Draws a beam from this sprite to `field_28_pSprite` (it must be a `code_obj1_4` sprite).
  - Splits the delta into `max(|dx|, |dy|) / kFpOneSixth_6FD364` steps and spawns a state-43 beam segment particle at each step's midpoint.
  - Then puts this sprite on a circle around the target. The angle is the target angle + `kAng180_6FD3EE`, plus rng jitter in sub-states 4/5.
- **Shared returns:** all three `return true` paths share one block, so it uses the nested form.
- **Point slots:** the original reuses the `src` slot for the circle offset and `dst` for the final position.
- **What's left:**
  - The original sets EH state 5 before anything else, so five `Fix16_Point`-like locals are constructed with no code.
  - Our build calls `Fix16_Point()` out of line for two of them.
  - With `Fix16_Point_POD` locals instead it drops to 0.106. A first draft without the nesting scored 0.168.
- Added `Fix16::operator/=` (out-of-line copy at 0x539F90) to fix16.hpp.
- Oct 5: 574 lines. The frame is 0x1C too big (scalar temps), and the original passes the `Ang16` sum to
  `AssignNormalized_409300` as a 32-bit temporary.
- Oct 9: MATCH (4 -> 0, found by the permuter). The last diff was the operand order of the x add in
  `dst.SetXY(target); dst += src;` (`add %edx,%esi` vs `add %esi,%edx`; y already matched). Fix: declare the
  `Fix16_Point_POD target` local ahead of `src` (anywhere before it; after `src` it stays at 4). An operand dump
  of C2 (Scripts/regalloc/opdump.py) showed the order is decided before register allocation, by commutative
  canonicalisation over symbol order: the first operand becomes the 2-address destination. Source spellings of
  the add (operand order, raw `mValue` sums, `Fix16(...)`, other destination points) did not move it.

## Particle_4C::UpdateSkidOrScrapeSpark_state_40_41_53A280 (MATCH, see "Particle pass (9.6f unpaired counterparts)")

- 0.161. The spark sits on `field_28_pSprite`:
  - **Car:** the spark goes at a corner of the car's box (half width/height plus constants, sub-states 1–4), rotated by the car's angle. State 40 and 41 use mirrored corners. The id is base + sub_state + 200.
  - **Ped:** an offset rotated by the ped's angle plus `Char::field_98`. The id is base + sub_state + 197.
- Needed `#include "Car.hpp"` (compare_builds is unchanged) and three new globals (`kFpMinusOneThirtySecond_6FD3C0`, `kFpPoint2PlusOne64th_6FD5A8`, `kFpPoint4_6FD2F8`).
- **Open question:** our build calls `Fix16_Point_POD::Fix16_Point_POD()` out of line for the `Fix16_Point offset` local. The original constructs it inline, as it does for all five points in `538AC0` (where we call it twice). The ctor is empty and the struct isn't exported. Unexplained so far.
- Oct 5: 160 lines. The original's two rotation branches put sin/cos in swapped stack slots and aren't
  tail-merged; ours are merged.

## Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0 (WIP, was STUB)

- 0.313 on the first write-up. An impact burst attached to a car or ped (`field_28_pSprite`):
  - **Ped:** the source velocity is the ped's `GetVelocityVector_45B520`.
  - **Car:** the velocity is `GetPointVelocity_561350` at the gun-model (114) or fallback-model (248) attachment point. That is the same attachment code as `ParticleManager::EmitImpactParticles_53FE40`.
  - The burst moves along a random spread angle (`/ 71`, `Normalize_406C20`).
  - **On a hit:** it moves `ParticleManager`'s `field_0` (state 31) or `field_4` (state 34) to the hit. It also sets the damage owner from the shooter's `field_267_ped_ref_idx`. On a ped hit it calls `HandleGenericImpact_553E00` and `ScriptManager::RecordWeaponHit_512C00(id, 194/198, 1)`.
- **Return block:** every failure check in the original jumps to one shared `return true` block. Ours uses early returns, so the next step is the nested form.
- Uses `Fix16_Point::RotateByAngle_40F6B0` for the rotations. The other `Particle_4C` WIPs write the same rotation out by hand.
- Oct 5: 860 -> 488 lines. Left: stack slot order, frame 4 bytes bigger (the original spills `pB4`/`pCar` to
  0x1C/0x20).

## ParticleManager::GunMuzzelFlash_53E970 (WIP, was STUB)

- 0.120, with the right structure. It spawns the corner sparks that `Particle_4C::UpdateSkidOrScrapeSpark_state_40_41_53A280` then updates:
  - **Car:** two sparks (states 40 and 41) at the mirrored corners of the car box.
  - **Ped:** one spark (state 40) at the `Char::field_98`-relative offset.
  - It does nothing when `bSkip_particles_67D64D` is set.
- The original computes `sin * kFpPoint1_6FD2E8` and `cos * kFpPoint1_6FD2E8` into a temporary and never uses them in the car branch. That is kept as `unused`.
- **What's left:**
  - The original's EH state is 4 before the first branch and 7 inside the car branch, so there are more destructible locals declared at the top than ours.
  - Register choice for the zero registers (ebp/ebx swapped).
- Oct 5: like `EmitFlameStreamSegment_53F4C0`, the original has EH state 4 with five `Fix16_Point`s (frame
  0x4C). All 120 declaration orders were worse.

## Weapon::TraceBeamToHitTarget_5DE4F0 (MATCH, was STUB)

- 0.262. This is the electro-baton beam: it aims `gObject_5C_6F8F84->field_58` from the owner ped to `field_198`, its target.
  - If the distance is more than `kFpThree_706EC4`, it drops the target.
  - Otherwise it steps the beam along the line (`dist / kFpPoint1_706CF0` steps, at least `kFpOne_706EBC`), stopping at map walls (`CheckBulletWallCollision_5A2440`).
  - On a car hit, or a hit on a ped not in states 8–9, it sets the weapon's `field_4`.
  - Then it marks the target as shot by the owner and calls `DrawElectricArc_5DE910`.
- `DrawElectricArc_5DE910` (0x772 bytes) was missing from the source entirely. It's `void __stdcall (Fix16_Point by value, Fix16_Point&, Fix16 z)`, worked out from the call site, and now matches. Both point arguments are `get_x_y_443580()` of the target's sprite.
- Changed the return type to `void`, since nothing sets one. `electro_batton_5E0740` still matches.
- Oct 5: 230 -> 192 lines. Left: frame 0x28 vs 0x24; the original's atan2 temp, `dist` and `u8 i` share
  0x10, and the angle is in `bx`.
- Oct 9: 99 -> 0 (**MATCH**). Four changes:
  - The cos multiply of the step is the out-of-line `Multiply_408680` (the same symbol as the length's `x * x`),
    the sin one the inline `operator*`.
  - The radius is a by-value parameter of an inline `BeamStep_5DE4F0(angle, step_len, step_x, step_y)`, so
    `step_y` is no longer address-taken: the store/lea of the radius and the store/load of `step_y` are two
    2-ref symbols sharing one slot (slotlog), which gives the 0x24 frame. Alone that gives 148: `step_y` is
    now a live range in the sin/cos block, whose N goes 11 -> 12, so `angle` (priolog) rises to prio 38 > 36
    of the `dist << 14` pair and keeps ebx.
  - `field_198_hit_target_ped->field_1AC_cam.x` instead of `get_cam_x()` in `delta` removes one live range
    from the first block (N 23 -> 22), `angle` drops to 36, ties with the pair and loses (tie-break): 28.
  - `SetTargetHit_433810(1)` in both switch cases and `SetAttacker_433BF0` after the loop fix the round-robin
    rotation in the i++, car_2 and post-loop blocks.

## Weapon::ChainShockTargets_5DFB60 (WIP, was STUB)

- 0.146. This is the shocker's chain lightning:
  - It collects the sprites in a box around `a3` (`gSpriteGrid_1_679208->CollectRectCollisions_477F30`). The box is `kFP16Two_706EC0` wide for the first link and `kFpOne_706EBC` after that.
  - For each ped or car within the angle window (`kAng45_706D6C` / `kAng315_706E28` around `a4`), that has map line of sight (`IsProbePathClear_4E5640`) and isn't already hit (`gWeapon_8_707018` list), it does three things. It draws the arc (`DrawElectricArc_5DE910`), recurses once (`a2 < 1`), and shocks the ped or damages the car. The car damage is `AccumulateDamage_43DA90(300)`, with scoring for the player.
  - At the end it takes one ammo with a 1/2 chance.
- The ped branch normalises the angle difference out of line (`Normalize_406C20`). The car branch normalises it inline (the `Ang16 operator-` normalising ctor). Written to match.
- Both branches compute `Max(Abs(back_x), Abs(back_y))` and never use it. In the ped branch the y subtraction is the out-of-line `Fix16::Subtract_436A00`.
- Changed the return type to `void` (nothing sets one). `shocker_5E06B0` ignores it.
- **What's left:** the original frame is 0x1C bytes bigger.

## Ped::CopyStatsFromPed_45B5B0 (MATCH, was STUB)

- About 100 field copies in the original's order, plus single-bit copies of `field_21C_bf`. The bit copies on `field_224` (declared `char_type`, used as a byte of flags) are written as `((dst ^ src) & mask) ^ dst`. Then three `Ped` helper calls, and `field_0_patrol_points[0].field_0/1 = 0`.
- Generated from the target asm, using a VC6 `offsetof` dump of `Ped` to get the field names.
- `field_1AC_cam` has to be copied one component at a time: a struct assignment copies through pointers.
- Changed the return type to `void`. The PedGroup callers ignore it.

## ShockPedsAroundSprite_5DF270 (MATCH, was STUB)

- 0.135. This is the shocking hit search, called by `Ped::ManageShocking_45BC70`:
  - It collects the sprites in a box of width `a2` around sprite `a1` and walks them nearest first (`TakeClosestSprite_5A6EA0`).
  - With `a6` set, every hit nearer than `a6` must be inside the angle window. Otherwise it gives up and sets the weapon's `field_4`.
  - Then it shocks the peds outside the window (or every ped when `a3 == 0`) that have line of sight, and draws the arc with `DrawElectricArc_5DE910`.
  - With `a4` set it uses `TakeDamage(3)`. Otherwise it adds 3 to the shock counter and stops after the first ped.
- Moved from Ped.cpp to Weapon.cpp, where its address falls (between `DrawElectricArc_5DE910` and `ChainShockTargets_5DFB60`). It's declared in Weapon.hpp.
- Now `void`, with `a6` typed as `Sprite*` (it's compared with the hit sprites). `ManageShocking_45BC70` still matches.
- Oct 9: 210 -> 0 (**MATCH**). The unused distance calls `Max_44E540` (the original's only Max symbol), via a
  local `MaxAbsDistance_5DF270`: 208. `if (!a4) {shock} else {TakeDamage}` gives the original's EH states
  (0/1 for the shock branch's get_x_y temps, 2/3 for the damage one) and frame 0x5C: 96. The a6 loop is
  `if (pHit) do {...} while (pHit);`: its exit then jumps to the final tail, which stays last (a `while`,
  `for` or `for (;;)` puts the tail right after the first loop): 0.

## Garage::GaragesService_5349D0 (WIP, was STUB)

- 0.417. The park-in-garage state machine, driven by `field_C`:
  - **1, drive in:** after the car-box collision test with the garage rect (`CollisionCheck_5A0320`), lock the car and the player's controls. Push the car toward the midpoint of the two touching box corners, normalised and scaled by `kFpPoint1_6FCF10`.
  - **2, settle:** keep pushing until the box is fully inside, or until 300 ticks pass. Then zero the velocity for `field_3C` (30) ticks.
  - **3, parked:** close the doors, kill the passengers, walk the driver (or `field_14`) out to the target, and reset the garage.
- `field_28` / `field_2C` were two `s32`s, but the code uses them as the push vector. They're now `Fix16_Point_POD field_28_push_dir`. The ctor (MATCH 0x534E80) still matches with `.x` / `.y`.
- `GetHeadingForDoorFace_5345E0` (0x55: door face to ped heading, an `Ang16` returned through a hidden pointer) was missing. It's now a `STUB_FUNC`.

### GetHeadingForDoorFace_5345E0 (0x5345E0): MATCH
- Door face to `Ang16` heading: a 4-entry jump table over four `Ang16` globals, with the default sharing case 4's block.
- `case 4: default:` gave an if chain (0.57). A separate `case 4` plus `return` after the switch gave the table (0.62). The permuter then moved `case 4` to the top to fix the register alternation (1.0).

### TurnAngleToward_405DA0 (0x405DA0): MATCH, first try
- Turns an angle toward a target by at most `*pSpeed`, the short way round, then wraps it into [0, 2pi). It's the same shape as `SmoothApproachAngle_405CE0`, written with the same `Fix16` globals and the same two wrap loops that `WrapAngle_40E790` uses.

### IsAngleWithinTolerance_405E20, ClampAngleAroundTarget_405E80 (0x405E20, 0x405E80): MATCH
- `ClampAngleAroundTarget_405E80` clamps an angle into a +-`kAngFix16QuarterCircle_669140` window around a target, allowing for the wrap. It then returns whether the angle sits on either edge, tested with `IsAngleWithinTolerance_405E20`.
- `IsAngleWithinTolerance_405E20` (unmarked until now) only matched with an `s32` return (`mov $1,%eax`). The caller still tests `%al`, so the calls are cast to `(u8)`. `ClampAngleAroundTarget_405E80` returns `s32` too.
- The permuter did the rest of 405E80: assign `lo` before `hi` in every case so the shared `*pCur = lo` block tail-merges (0.63 to 0.93), and read `*pTarget` directly instead of through a local `t`, which fixes the `lea` operand order (to 1.0).

### Fix16_Point_POD::AddAssign_5E40C0 / DivAssign_5E40E0 / MaxAbs_5E4140: MATCH, first try
- These are out-of-line copies emitted after Weapon.cpp's functions, used by `DrawElectricArc_5DE910`: `+=`, `/= Fix16` and max(|x|, |y|). The csv names them `Fix16::sub_...`, but they're `Fix16_Point` members (`this` is a point).

## Round: remaining non-CRT stubs (Oct 2)

### Net_4DA9B0 (0x4DA9B0): MATCH, first try
- Re-sends one earlier frame's inputs to one player: fills `gInputSendData_6F5B18` (length 8
  with the sync check, else 4) and calls `NetPlay::SendToPlayer_521630`.

### ScriptManager::SetGeneratorTypeForCar_511A70 (0x511A70): MATCH
- Looks a car model up in the script's car list (`field_340_car_list`, read as bytes) and sets
  the generator's type from `kDecidePowerupGenTypes_6212F0` (0x41 when it isn't in the list). The second argument
  is a `Generator`, not a `SCR_CMD_HEADER`.
- It uses `gScriptManager_6F8060` instead of `this`. 0.957 to match by writing the compare as
  `car_model == *pList` and the increments as `pList++, i++`.

### FileByteSum_4DB120, sub_4DB2E0, FatalErrorMsg_4DB410, CompareRemotePlayers_4DB440: MATCH, first try
- The network sync check. `sub_4DB2E0` fills a packed 0x1F-byte `SyncCheckData`: debug
  flags, level file size from `_stat`, byte sums of the script and `data\nyc.gci`, language and
  player index. `CompareRemotePlayers_4DB440` quits through `FatalErrorMsg_4DB410` (video off,
  message box, `exit(1)`) naming the player and file that differ. The original passes an extra
  unused argument to the last `sprintf`.
- The format strings and the two helpers needed the asm dump. `dump_target_asm.py` on
  `claude/target-asm-request` now also dumps strings (and other data) referenced by
  `push $imm`/`mov $imm` into `target_data.json`, cut at the NUL when it looks like text.

### CarManager::SpawnCarOnRoadNetwork_4458B0 (0x4458B0): MATCH (near36, see the "Agent near36" entry)
- Finds a junction near the point (`RouteFinder::FindOffScreenRoute_58A130`, whose `s16` result the original
  narrows to `char`), heads out of it, then walks the road like `SpawnBusAtValidRoadPosition_4453E0`
  until a free, off-screen spot is found. The car gets an AI following the route.
- Left: the dead-parameter-slot assignment (see matching_quirks.md). A `dir` local for the
  junction switch, `ToInt()` written inline and the permuter all made it worse.
- Oct 5 (449 lines): the junction switch on a `dir` local (edi) with `default: dir = road_direction` (469
  alone). Blocker: the corner switch's merged case tails (the original's down_2 jumps into up_1, ours the
  reverse).

### sound_obj::PoliceRadioMessageGeneration_426790 (0x426790): MATCH
- Picks the most serious crime reported this frame (`CrimeReportQueue::TryPopOldestReport`, crime 9
  only when nothing else was reported), counts down the radio timers, then queues the dispatcher
  lines for a new wanted level or one random chatter line.
- 0.998 on the first build. It matched once `best_crime = 0` was declared before the two
  `u8 = 0`s. It also needed the empty `sound_obj::nullsub_4` (0x427330) and CrimeReportQueue.hpp.

### Police::UpdatePursuitTargets_56FBD0 (0x56FBD0): MATCH
- Updates each call for service: wanted level from the criminal's stars, then the state
  (send crews, add SWAT at 4 stars, stand down at 5/6, clean up when the criminal is gone, and
  case 5 re-sends crews when the criminal gets away from the searched spot).
- 0.590 -> 0.629: share one `count` and one index `j` across the loops (the frame was 0x2C).
  0.690: state 5 before state 4. 0.802: case 0's inverted `if`. 0.924: the distance check
  written out. Match: `if (!(dx > dy)) dx = dy;` instead of the ternary.

### PlayerScoreTracker::AwardPedKilledScore_592660 (0x592660): WIP 0.343
- Scores a ped kill, the ped counterpart of `AwardCarDestroyedScore_592DD0`. Points depend on the victim's
  occupation (cop, army, SWAT, FBI, gang members, Elvis with his own counter) and the kill type
  (`field_290`); network kills of players use a separate table. Then the exploding score, cash
  and the crime report (6/7/8/9).
- The original lays the kill-type switch out inside the occupation switch, and the Elvis case
  jumps past it. There's a `goto` for now. The six occupation flags live in two dead parameter
  slots and two stack bytes. `this` and the victim ped get each other's registers.
- Oct 5 (376 lines): the occupation switch layout (kill-type switch after the army case, the others jump back
  into army's zero stores) and `movb $0` vs ours a zeroed `bl`. Seven case orders and flag types didn't help.

### Char::HandlePedCollision_548BD0 (0x548BD0): WIP 0.592
- A 5x5 switch on both peds' `field_238` types. It covers Elvis followers, pushing the other ped
  away (`atan2` + 180 degrees, with `Normalize_406C20` or the inline `Normalize`), slowing down,
  turning 30 degrees, stepping back to the saved position, and cops arresting a wanted ped.
- 0.457 -> 0.592: case order from the jump tables, the `occ != 43` branch first, and the
  differences passed straight to `atan2`.
- Oct 5: 518 -> 162 lines with the atan2 angle written out at each site (0x4C frame). Left: angle2/3
  slots (0x10/0x12 vs 0x20), site 3's operand order, the last site's angle in `pOther`'s slot, and the
  `field_10 = 1` tail merged into the type 4/6 copy (the original keeps type 5's).
- Oct 9 (16, unchanged): 9.6f 0x494280 writes all five sites as `atan2(..).operator+(kAng180)` (the last
  one `+ kAng180 + kAng16_6FD888`) and uses getters (`GetPedType_420B70`, `get_ped_state_1_48A4C0`,
  `is_player_41B0A0`, `get_id`, `GetInternalObjective_403A90`, `IsLawEnforcement` = 0x433190) plus two
  unrecovered Ped helpers 0x493000 (set collided char, flag |= 4) and 0x493040 (Elvis version, &= ~4, then
  voice event 22 via 0x433DD0). So the out-of-line Normalize at sites A/B/1 is most likely the budget-cut
  `?Normalize@Ang16` copy (inl.sh: site 1's operator+ needs nested budget < 111, i.e. about 10 more free
  sites after it; 12 dummy `Fix16` locals reproduce the out-of-line call). The operand order is still wrong:
  opdump shows the swap happens in the tree pass between boundaries 107659c0 and 107659dc
  (C2 0x1070A82D -> 0x10706846 tree build, add reassociation at 0x10708B81), where the folded add puts the
  `(%eax)` deref first and kAng180 second. Probes (`p.cpp` style, global+global) put the rhs first, deref vs
  global always the deref first, two param derefs by parameter, so no source spelling at site 1 gave `G`
  (top-level either order, const-ref binding (global first but folded to the slot), free/member helpers,
  `Ang16 ang = kAng180; ang.rValue += ...`). Oddly, a free `AddNorm` helper at site 1 that returns
  `Ang16(a.rValue + b.rValue).Normalized_406C20()` flips *site 3* to global-first with identical IL at
  107659c0, so the order depends on some state outside the expression (not reversed). Site 2: the chain
  form keeps the angle in a register (the original spills it to `pOther`'s slot); `angle + word` helper
  variants (by ref, copies, pointer, s16 sums) are all 76-84.

### MapRenderer::DrawDiagonalWall{UpLeft,UpRight,DownLeft,DownRight} (0x4EE7D0..0x4EEA40): MATCH
- The bodies were already written, but the addresses weren't in the csv, so the markers were
  commented out. They match the raw bytes in `target_extra.json` (0x64 bytes each). The calls
  and globals check out. Each now has a csv row and `MATCH_FUNC`.

### ConvertCycleCount_5BEED0 (0x5BEED0): MATCH
- `return (u32)cycles / gCyclesPerMs_705334;`. It needed the normaliser fix for `divl mem`.

### arc_tan_table_init_4052D0 (0x4052D0): MATCH
- The tangent table initialiser. The dump now reads the x87 constants of the `target_extra.json`
  functions too: pi and 1/720, then 16384 from `Fix16(f64)`. The two multiplies and the
  separate down counter needed the spellings in matching_quirks.md. Its csv row is new.

### sound_obj::Release_41A290, Char::IsThreatToSearchingPed_553330: now verified
- Both were `MATCH_FUNC` without a csv row. They're tail-jump thunks and match.

### sound_obj::ProcessEffectOnlyObject_41E850 (0x41E850): WIP 0.970
- A map object's sound by kind (`Object::field_26`). 40 case blocks set the sample, release,
  range, distance and volume. VC6 merges their tails, so each case is written out in full, in
  the jump table's address order. Then come countdowns for the occasional kinds, the sample
  counter `gType12SampleIndexCounter_6751E4`, and the queue.
- 0.716 -> 0.907: the countdown `if (!w) {...} else { w--; return; }`. 0.970: the countdown
  cases in address order and an unsigned sample index. One register difference is left.
- Oct 5 (40 lines): the rate line. The original copies the first argument to `eax` and reloads `field_14`
  for `RandomDisplacement`; splitting the statement reloads but spoils registers (74). 300 permuter
  iterations: nothing.

### AmbulanceTask::HandleObjectiveState_4FAAC0 (0x4FAAC0): WIP 0.961
- The paramedic crew loop. Each ped of the crew, through `gParamedicCrewPed_6F6D60`, walks to a patient in
  `field_10`, revives them (cops come back as cops), then gets back in and leaves.
- 0.485 -> 0.724: case order 14, 0, 28, 36, 16, 35. 0.835: the `field_225 == 1` branch of
  case 14 first, with an explicit `else` for the no-car path. 0.892: one `field_8 = pPatient`
  after the whole `field_23C == 99` branch, which VC6 copies into each path without folding the
  NULL. 0.961: case 35 as three branches. Left: the load order of the distance check (the
  original loads `y` first) and the copy of the objective target. A `Fix16_Vec` struct copy made
  that worse.

### PoliceCrew::State5_PursueOrChase_572920 (0x572920): WIP 0.396
- The chasing crew, built on the matched `State3_AlertedSearch_572340`. Members follow the criminal on foot, or
  get back in the car when the criminal is far away or fast. The crew-state check goes in the
  sibling's order (`!= 3` first). Left: the original puts the two "timer ran out" blocks at
  the end of the function, and the case tails merge differently.
- Oct 5: 217 -> 138 lines. Left: which block keeps the merged `SetObjective` tail, and the 0x8000000 mask
  in a register vs an immediate.

### Map_0x370::MovePosAlongDirection_4E5D10, GetLateralOffsetInBlock_4E5D70, GetForwardOffsetInBlock_4E5E00: match
- Small road helpers of the two road followers below: move x or y along a road direction, and
  the distance to the block edge across or along an angle's face. Their bytes came from the
  dump's extra address list. They take `this` but don't use it, so they're members. Their csv
  rows got the `Map_0x370::` prefix.

### Map_0x370::AdvanceAlongRailway_4E6660 (0x4E6660): WIP, one instruction pair off
- Moves a point `dist` along the road, following the arrows, and returns the final direction.
- 0.56 -> 0.99 (registers counted): the "block under or at z" lookup as an inline that writes
  through a `gmp_block_info*&`. Then the frame: the reversed angle as a temporary through
  `Ang16::Normalized_406C20()`, the final z in a block scope, and `bTurned` declared before
  `x`. The early exits jump straight to the shared exit, so they're `goto done` (the
  original's tail code is shared, not duplicated).
- Left: in the `side == 0.5` branch, `SnapZToRailway_4E65A0(x, y, &z, 1, 1)` pushes `%ebx`, which still
  holds the 1 loaded at the top, where the original pushes `$1` twice. Literal type (`true`,
  `TRUE`, casts), an inline wrapper, a variable for the first 1 and declaration order made no
  difference. Moving `pPrev = pBlock` before the call fixes the pushes but moves the `mov`.
  The permuter's best results only shuffled jump offsets.
- Oct 5 (4 lines): a variable 1 or an inline param 1 both fold back into `ebx`.
- Oct 9 (agent map, still 4): `opdump.py` shows the 1 is a single optimizer CSE value, defined at the
  first `SnapZToRailway_4E65A0` call and used by every `1` in the function (pushes, `direction = 1`, `bTurned = 1`);
  `!bTurned`, `bTurned + 1` and `to_edge > kFpZero` for the argument fold into it too (48). Its final
  piece is coloured last (`ralog`: prio -8 now, -15 with `pPrev = pBlock` after the call, which then also
  covers the two pushes). With the copy after the call the call and the copy are in one IL block, so the
  constant is excluded only by an instruction-level conflict in `ebx`. A diagnostic that keeps `pPrev`
  live through the whole function only spills `pPrev` (pushes stay `%ebx`), and a lone `2` in the
  call is not cached while `2, 2` gets `ebx`: the original must have some *coloured* value in `ebx`
  across those pushes, which nothing in the asm shows. Not found.
- Oct 10 (agent map7, still 4): `pPrev = pBlock` before the `GetForwardOffsetInBlock_4E5E00` call or before the `to_edge > 0`
  test spills `pPrev` (64). `pPrev`'s pieces prefer `edi` (ralog score -3/-5) but `edi` is disallowed by
  pBlock's whole-function web, so they take `ebx` either way.

### Map_0x370::AdvanceAlongRailwayChecked_4E7190 (0x4E7190): WIP
- The reverse road follower. When it runs off the road it looks for a turn in the neighbouring
  blocks, via `gMap_0x370_6F6268` rather than `this`, and returns the opposite direction.
- Current state: "Map_0x370::AdvanceAlongRailwayChecked_4E7190 (Oct 13)" below. The notes from here to there are older.
- Same helpers as AdvanceAlongRailway_4E6660, plus the null-checking lookup. The function runs out of inline
  expansions (see matching_quirks.md), so the neighbour z offsets use raw `mValue` arithmetic
  and the arrow check and `dist` update are written out. Left: `dist` and `pPrev` swap `%ebx`
  and `%ebp`, the constant cached in `%ebp` before the first switch, and the neighbour arrow
  check's `xor`/`test`, which needs an inline the budget can't afford.
- Oct 5 (196 lines): a ternary keeps the unfolded test but moves things to `ebp` (272).
- Round 8 (skeleton 4 -> 0, structure 18 -> 6, full 196 -> 218): `KeepDir(d, want)` inline for the
  neighbour arrow check, paid for by `(last_z - kFpOne_6F6110).mValue >> 14` instead of `.ToInt()` in the
  four neighbour lookups (with all four `ToInt()` the inline pushes two `operator-` out of line, 756).
  Left: the original keeps the KeepDir result in `ebp` (`mov %eax,%ebp; cmp $3,%ebp`), ours tests `eax`
  and copies after; `dist`/`pPrev` swap `ebx`/`ebp` again; the cached switch constant is 2 instead of 1;
  a few slots. A by-reference KeepDir, a void one, `d = Get(); d = KeepDir(d)` and a result copy inside
  the inline all fold or change nothing. Case order in the two direction switches is canonicalised
  (no effect). The fully raw `(last_z.mValue - k.mValue) >> 14` keeps the registers (202) but loads the
  neighbour args in the wrong order (structure 32).
- Round 6 (218 -> 170): the loop's green-arrow step was semantically off. In the original a null first lookup
  jumps straight to the not-green branch (`test %esi; je 0x6d7`), so the `pBlock != pPrev` step sits inside
  `if (pBlock)` after the slope re-lookup (written out). Everything up to the KeepDir block now lines up at the
  same offsets. Left: KeepDir's temp gets `eax` (ralog prio 72: pref eax -2 vs ebp -1; the original coalesces it
  with `new_direction` in `ebp`); the `dist`/kFpOne-CSE `ebx`/`ebp` swap (dist prio 138 avoids ebx because the
  byte `bTurned` live range, only-ebx, adds 1500 to its ebx score; the CSE temps of kFpOne are the prio-132 k=3
  ranges); the cached switch constant (2 vs 1); slots: in the original `tmp`, the `pPrev` spill and `pBefore`
  share one slot below `last_x` (so it has more than 5 refs), ours puts `tmp` above `last_y` and pPrev/pBefore apart.

### PublicTransport::SpawnTrainsFromStations_578860 (0x578860): WIP 0.90
- For each of the first 10 stations with wagons: takes a train, places the wagons and the engine
  behind the stop zone along its green arrow, takes the wagons off the car pool's active list,
  and gives the engine AI, a driver and a light. The spawns are `SpawnCarAtCorrectZ_426E40` with
  the scale passed in (`CarManager::SpawnCarAtCorrectZ_Scaled`, with `const&` rotation and scale so
  the globals are read at the push).
- Left: the original keeps the byte of the axis that only gets the 0.5 offset in a stack temp
  across `GetWagonType_577f80` and adds it after the call. That's 4 temps, the 16-byte frame
  difference.

### PoliceRoadblock::CreateRoadblock_575FF0 (0x575FF0): WIP 0.80
- Scans for the road's edges along y (orientation 2) or x, checks the rect, then fills the lanes:
  cars on the odd lanes, barrier pairs and guards on the even ones. Three inline "first free slot"
  helpers.
- 0.73 -> 0.80: z passed to the barrier and guard spawns as a plain `u8` (see matching_quirks.md).
  Left: the scan switches' case layout, the register for `dist`-like temps, and parts of the
  barrier and guard position arithmetic.
- Oct 5 (529 lines): the original puts `bEdge` in the dead `z` parameter slot (0x88); ours gives it to the
  block-type switch temp.

### DrawDebugLine_5D7DD0, ProjectWorldToScreen_5A5690: match
- See matching_quirks.md for the line plotter's parameter reuse and zero step.

### NoRefs_sub_5B1170 (0x5B1170): match
- A 5 KB unreferenced test-scene builder. Transcribed with a small interpreter over the listing
  (track pushes and registers, turn each call into a statement), then one fix: the cab position
  passed as plain ints.

### Fix16 out-of-line operator copies, Fix16_Rect::MakeRect_4E6280: match
- See matching_quirks.md. `MakeRect_4E6280` stores left, top, right, bottom in that order.

### Near-miss pass, batch B (2026-10-02)

Each was a few asm lines away from the original. What is left and what was tried:

- `sound_obj::ProcessPoliceRadioWordsPlayback_427220` (0x427220): known unexplained cmp-before-volatile-load; tried volatile u32, index locals, precomputed bool, >14, cast-volatile store.
- `KeyboardLayout::GetLayout_4D6000` (0x4d6000): lea &v2 scheduled before the two KLID byte loads in orig; tried decl orders, u16 copy, store order, result local, temps.
- `PlyDat::sub_56BA60` (0x56ba60): len=126 store vs outer loop counter init order; tried len at every position, decl order, struct copy, pStats local, 600 permuter iterations.
- `MenuItem::sub_4B6330` (0x4b6330): orig reloads field_6E (cmp 0x6E(%ecx),%ax) in loop cond though nothing in the loop stores; VC6 CSEs it to old_count's reg whatever the spelling (s16 old_count, casts, volatile worse, 800 permuter iters). Same issue in sibling 0x4b6390.
- `DrawKeyHint_4B7E10` (0x4b7e10): xpos load before the arg-slot push; tried s32/u32 ypos/xpos params with casts, branch inversion, explicit Fix16 (inlines ctor, worse).
- `CarPhysics::ShowPhysicsDebug_559430` (0x559430): lea 0x818 (field_650 this) placement around pushes; theta local, pText reorder, 600 permuter iters.
- `SetGamma_5D9910` (0x5d9910): matches (0) just by uncommenting gErrorLog_67C530.Write_4D9620, but commit e538f1b8 (Valps, 2026-09-30) demoted it from MATCH on purpose because that call crashes the standalone exe at boot. Main session/user should decide.
- `Car::sub_43B2B0` (0x43b2b0): known unsolved return width (bool call result returned unextended, other paths eax); not retried beyond analysis (PedTypeIs_45EDE0 has 96 callers testing al).
- `MapRenderer::Set_UV_4F4190` (0x4f4190): fmuls (1/16384) scheduled after the idx load in orig; AsFloat/ToFloat/mValue*k/local float, 400 permuter iters (x87 scheduling, cf. Draw*Sided* note).
- `Hud_Brief::ClearAllBriefsWithPriority_5D4890` (0x5d4890): known: ebp shrink-wrap (pushed after null check). Code otherwise identical. Tried if+do/while, early return, break, if(pIter) Start(), decl order, 500 permuter iters. VC6 does shrink-wrap in similar matched loops (SpriteList::RemoveAllExceptRngValue_5A6C40).
- `Car::IsImmuneToExplosionType_43B850` (0x43b850): known: u16 load then test $6,%ch; tried IsFlagSet_411930 inline, local copy, shifts, casts, != 0.
- `RouteFinder::SearchToDest_589E20` (0x589e20): known: loop-top test of a flag known 0 on entry (unrotated while). Tried for(;;)+break, && condition, if/else, return in loop, char/s32 flag.
- `Object::GetExplosionTypeForItemDefinition_526830` (0x526830): known: switch clobbers value (add $-39) and reloads param in default; tried direct returns, default return, param reassign, switch(a1-39), (u32) switch, result=a1 init.
- `Map_0x370::do_process_loaded_zone_data_4E8E30` (0x4e8e30): base+index operand order in two places (zone-info loop: offset reg then add field_334; mov %bl,(base,idx)); 9.6f has our order. Tried + operand swaps, byte offsets, for loop, local placement.

### Near-miss pass, batches A2 and B2 (2026-10-02)

- `Camera::UpdateBoundaries_435B90` (0x435b90): no change. only diff: reg alloc in final field_20 = field_78 +/- kFpThreeQuarters_67691C block (right: field in eax/dword in edi swapped); operand order swaps have no effect; 9.6f-style rewrite (one v, checks on fields, v*=) much worse
- `Car::HandleUserInput_4418D0` (0x4418d0): no change. only diff: 'cmp %bl,%al' (bl=0) vs our 'test %al,%al' after HandleRoofTurretRotation call; tried !=0, !=(char)0, ==true, !=field_B8, local zero var, combined condition; same in 9.6f
- `CarManager::dtor_446DC0` (0x446dc0): no change. only diff: last delete (gSprite_Unused_677938) loads ptr into ecx then mov ecx->esi, ours esi then esi->ecx (TrafficSpawner delete just above uses esi in both). Dropping the if made it worse
- `Ped::ComputeAimAngle_45C9D0` (0x45c9d0): no change. VC6 duplicates the return tail into the atan2 branch (forwarding the stored angle) where orig jmps to the shared reload tail; tried branch inversion, rValue stores, named temp, getter, 500 permuter iters
- `Ped::Deallocate_45EB60` (0x45eb60): no change. bitfield b0 clear: orig dword load, and $0xFE,%al, dword store, scheduled after the timer store; ours and $-2 on edx with field_16C load hoisted. Tried &= masks, u8 cast, reorder, inline setter (bool/u8/s32)
- `MenuItem::SelectPrevHorizontalIdx_4B6390` (0x4b6390): no change. original reloads field_6E in the loop compare (cmp 0x6E(%ecx),%ax), VC6 CSEs it to si in ours; same in 9.6f and in sibling 4B6330. Tried s16 old, swapping old/new init
- `MapRenderer::Draw4SidedDiagonalUpLeft_4EF880` (0x4ef880): no change. (skipped) known MapRenderer Draw*Sided* x87/vertex store scheduling, not attempted
- `AmbulanceService::ProcessPatientQueue_4FA500` (0x4fa500): no change. only diff: original interleaves load/sar/store for x,y,z (as if stores may alias), ours hoists the 3 loads; tried separate decl/assign, ToUInt8, stores through u8* pointers
- `AmbulanceTask::UpdateState_4FB330` (0x4fb330): no change. only diff: case 3 '>500' false path should jle back to shared epilogue (0x3F) rather than the adjacent duplicate pop/ret; tried return after state=5, inverted if, break in default
- `TagGame::SetNewFugitive_516590` (0x516590): no change. original reloads field_0 into edx (not esi/ecx) before SetPlayerArrowColour; with local pPlayer VC6 reuses esi, without it uses ecx and the else branch's gHud reg shifts too. Tried field/GetPlayerPed/pPed local/ref
- `NetPlay::EnumSessions_51E650` (0x51e650): closer, 18->7. wrong flag (orig 0x80 RETURNSTATUS, not STOPASYNC); else only fails on hr<0; nested success + single return -1. Left: else jge into the modem's shared return-count block
- `SpriteList::CleanupSpriteList_5A7080` (0x5a7080): no change. keep-branch block (pLast = pIter) laid out between the two unlink branches in orig; tried inverted conds, continue forms, if+do/while, nested ifs, 600 permuter iters
- `gtx_0x106C::GetSpriteTrueIndex_5AA460` (0x5aa460): no change. known unexplained (quirks list): default 'mov 8(%esp),%eax'. Tried default return direct, (s32) cast, s32 param (still ax and breaks 13 callers)
- `SpriteTree::dtor_5C5F10` (0x5c5f10): no change. same pattern as 0x446dc0: original looks like an inlined scalar deleting dtor (ptr tested in ecx, push esi + mov ecx->esi inside the if), ours keeps ptr in esi; tried moving ~SpriteTreeNodePool after use, an inline 'delete this' helper
- `SetWindowedMode_5D9510` (0x5d9510): no change. push $0x316 scheduled before the height arithmetic in orig; all operand orders compile the same, locals much worse, 500 permuter iters
  - Oct 9: the cause is a scheduling window break. `LIM=158:80,80,80,37 sched.sh` (window 4 cut
    right after IL node s38, `mov edx, window_height`) gives score 0, so the original has a window
    boundary (label/branch) or 43 extra nodes between the `window_height` load and the RECT loads.
    9.6f (0x4CB730, VC7) has the same order. No change from: RECTs at the top, inline
    `RectW/RectH` (34), an inline `FrameH(h, w, c)`, a `GetWindowHeight()` getter, a `flags` local,
    `== FALSE`, NULL/HWND_TOP, s32/LONG/u32 casts, `c ? D : D` (69), volatile (73). Integer casts add
    no no-op nodes.

### Near-miss pass, batch D (2026-10-02)

- `Map_0x370::ClassifyArrowOnSlope_4E6190` (0x4E6190): no change. only diff: original cross-jumps case 3/4 inner switch tails into case 2/1 (jmp into other case's dec/jne); ours duplicates. Inner case order, default:return 0, casts, if-returns: no effect
- `Gang::ApplyKillRespectChange_4BEF70` (0x4BEF70): closer 23->21. compare swapped. Left: original moves pGang to ecx and computes respect*reaction before the lea of field_11C[p], then reloads via full address; inline member helper, locals, casts, pointer: no change
- `Car::IsSpriteShrunk_43DC00` (0x43DC00): closer 28->22. return a != b (Fix16 op in first branch, .mValue in second: matches setne/xor shapes). Left: load order/regs (esi popped early in orig)
- `Player::AddCarToHistory_5645B0` (0x5645B0): closer 29->23. for(;i<3;p++,i++){ if(!*p){*p=new;return;} } then shift. Left: esi/edi swap of the two history pointers, shift stores through a copied pointer (mov %esi,%eax) in orig; decl orders, pointer alias, struct copy, memcpy: no change
- `Map_0x370::HasGreenArrowForPathDirection_4E5E90` (0x4E5E90): no change. same as 0x4E6190: original tail-merges identical HasBlockDesiredArrow calls across switch cases (case4-else = case3-if, case1-else push 2; jmp into it). Ternary/if-chain/compiler flags don't reproduce; likely the same unexplained cross-case merge
- `ScriptThread::Locate_509FD0` (0x509FD0): no change. register rotation only (eax/ecx/edx) in the STOP_LOCATE_CHAR_FOOT/CAR case blocks; pObj/typed local/getter/default position/velocity local: no change
- `ScriptManager::LoadStringTbl_5121E0` (0x5121E0): closer 24->22. str_count before if, single store after (empty path stores ax=0 like orig). Left: dead (len+9)&~1 in edi, tableSize test via bx instead of zero-extended stack slot, first-loop regs
- `FrameProfiler::DrawProfileHistory_4FFD90` (0x4FFD90): no change. x87 'fildl x; flds 630; fsub %st(1),%st ... fstp %st(0)' (x kept and popped) vs our fsubrs; double/f64 x, dead right/top locals, casts: no change (already in match_attempts)
- `Car::ManageTVAntenna_4425D0` (0x4425D0): closer 39->11. Ang16 towerAng; declared at top (9.6f), towerAng = Get...() (T x; x = f()). Left: sprite rot is loaded into cx and reused for the conversion, orig compares against memory and reloads; operand order, s32 NotEqual (9.6f 0x41CFF0 returns s32), towerFp local: no change

### Near-miss pass, batch F (2026-10-02)

- `Type_3_InitCarAlarmSound_4174C0` (0x4174C0): closer 0.822->0.915. if chain -> switch gives the original's `sub $0`/`dec`. Left: cases 0 and 1 compute the 0x7FFFFFE3/0x7FFFFFE7 multiply in ecx, original in edx
- `HandleTrainStationSound_414710` (0x414710): closer 0.684->0.961. zone read through `pTrainStation->field_10_pZone` each time, not a local. Left: original's failure jumps go to the success path's epilogue, ours to the shared one after the else
- `0x5D3B80` (DrawBrief): no change. identical except the y Fix16 ctor calls the duplicate copy FromInt_4926F0 instead of 4369F0 (duplicate-helper-copies quirk)
- `0x57DD50`: skipped, the known sete issue above
- `0x4D94E0`: no change. needs field_0 as a real ofstream member, which crashes the standalone build (see the source note)
- `0x554710`: no change. original pushes/pops ebp inside one branch (late-ebp-push quirk)
- `0x5552B0`: no change. layout only: original puts the shared `return 0` epilogue right after the loop's bottom test
- `0x541430`: no change. Ang16 sum is a 16-bit add placed before the point ctor, plus an epilogue-sharing difference

### Near-miss pass, batch G (2026-10-02)

- `Crane` dtor (0x47E5B0): matches if field_0..field_20 become Fix16_Point, but then the matched ctor 0x47E610 calls the Fix16_Point_POD ctor out of line. One-for-one trade, not taken
- `Frontend::DrawBackground_4B6E10` (0x4B6E10): no change. VC6 merges the two final retry blits into one tail (see Still unexplained)
- `Ped::HandlePickupCollision_45DE80` (0x45DE80): no change. ebx/edi pushed only after the early returns (late push quirk)
- `Frontend::GetNextUnlockedMainStage_4B7270` (0x4B7270): no change. ours goes branchless and doesn't hoist the loop flag load; 1800 permuter iterations, 54 -> 44 at best
- `NetUi::SetGameSpeedTextLabelAndSlider_51CFC0`: skipped, on the Still unexplained list

### Near-miss pass, batch C (2026-10-02)

- `TrafficSpawner::GetRandomTrafficSpeed_583750` (0x583750): closer 14->7. shared lo/hi/factor locals and one final lerp. Left: final sum in ecx, orig eax; by-value return, swapped operands, +=, a Lerp inline, `&(*p = x)`: same code
- `0x463FB0`: order of two blocks in the switch default; every spelling gives the same layout, 9.6f has the original's
- `ProjectVert_4EB940`: the MapRenderer x87 scheduling quirk
- `0x5AA9A0`: the door part fixes with a separate offset variable, but that shifts registers across the whole function (82 diff lines)
- `0x4CDF30`: ebx/edi swap, nothing moved it
- `0x5D4A10`: calls the duplicate Fix16(s32) ctor copy (documented)
- `0x5213E0`: return block order; while(cond) loop and a result variable also tried, both failed

### Near-miss pass, batches D2 and E2 (2026-10-02)

- `CarPhysics::ApplyHorizontalEdgeNudge_55EF20` (0x55EF20): closer 46->2, logic fix (y > 0 branch: negative impulse for 90..180, positive for 180..270; reversed angle through a temporary and Normalize_406C20). Left: the temporary is at 6(%esp) in the original, 4(%esp) in ours
- `sound_obj::UpdateCarRadioAudio_57E220` (0x57E220): closer 21->6. clamp to 100 after the paused if/else fixes the block layout. Left: scheduling only
- `DrawPlayerStatsHelper_5D61A0` (0x5D61A0): closer 23->16. no x_offset local fixes registers; any local for the 18/22 ternary swaps ebx/ebp back
- `DoorPool::dtor_49D570` (0x49D570): closer 21->20. ~DoorDataPool clears the pool head (9.6f 0x44C7F0). Left: missing EH frame, see the `<new>` quirk
- `Char::HandleObjectCollision_548840` (0x548840): no change. original EH state is 4 at entry (ours 1): three more destructible locals. Three dummy Fix16_Point locals get it to 11 diff lines (not kept, a guess). Success path also shares the epilogue in the original
- `TextureCache::ReadTextures_5B92E0` (0x5B92E0): matches exactly without the standalone guard `if (i > 992) return;`. Kept for now (decision: document, don't match): removing it brings back the original's out-of-range read. If a standalone-only guard macro is added later, this becomes a match
- `UpdateStatsForKiller_46F720`: closer 14->4. test the loop pointer after the loop instead of a flag. Left: one register in the group-respect branch
- `HandleCollision_522E10`: closer 17->16. ResolveCollisionWithPed_5229B0's third param is u8. Left: the original sends both arms of the inlined As2C check into one shared call
- `AdjustPlaybackRate_41A580`: closer 43->39. fixed-point maths follows the asm now. Left: this/difference register swap throughout
- `ResolveCollisionWithWorld_522B20`: closer 48->41. bug fix: the collision point is *pCollisionPoint (was an uninitialised local); Divide_442CB0. Left: EH state numbering
- `EnumAddress_cb_51E030`: no change. late ebp push
- `GetZoneOfTypeNearestCentre_4DF3E0`: no change. by-value abs/max helpers didn't help
- `UnlinkFromPursuitTarget_575650`: no change. switch value clobber (add $-3) vs our lea
- `EnumerateMaps_51BFA0`: no change. one `if (map_count > 0)` around the rest: 15 -> 51, reverted

### Near-miss pass, batch I (2026-10-02)

- `MapRenderer::sub_4F4250`, `sub_4F49B0`: closer 31->19. `T_gbh_DrawTile` takes the diffuse colour as u8 (pushed without zero extension). Left: x87 scheduling around the ProjectVert inlines
- `MapRenderer::sub_4EC450`, `sub_4ECAF0`, `sub_4ECE40` (and `sub_4EC7A0`): closer 47->28, 49->30, ->28. atan2(dy, dx) order, angle test `> 45 && < 225`, Fix16(f32) via 16384.0f, 4ECE40 uses GetTexture_46BB50. Left: x87 scheduling
- `MapRenderer::draw_lid_4EE130`: no change
- `Weapon::oil_stain_5E1DC0` matched once the z bound was `kFpEight_706EDC - kFpOne64th_706F70` and the half depth/lower bound got named locals (inline budget)

### Near-miss pass, batch H (2026-10-02)

- `MapRenderer::draw_left_4F3C00`, `sub_4F4600`: closer 31->16 with the u8 `T_gbh_DrawTile` colour. Left: the ProjectVertTop_46BD40 scheduling (Still unexplained)
- `sub_4DADA0` (0x4DADA0): no change. original puts the clear block and pager-clear tail in the middle of the show path; inverted if, early returns, bShow at outer scope: same or worse

### Near-miss pass, batch J (2026-10-02)

- `Sprite::ShrinkSprite_59E390` matched with `b = ReduceWidthBy(x); b |= ReduceHeightBy(y);`
- `Car::CarShrinkSprite_43DC80` matched with `Fix16(w << 14, 0)` and the sprite w/h read into locals (w first)
- `ConvertColourBanks_5D7CB0`: closer 0.146->0.638. Only a 10-byte `jmp +8; nop...` gap after the `pgbh_SetColourDepth` call is left; looks like a binary patch in the exe, likely unmatchable
- `Trailer::GetHitchPosition_407BD0`: closer 0.476->0.843. Explicit out-of-line y line (see "Big functions run out of inline expansions"). Left: eax/edi swap for offset.x/y and multiply order
- `GetDoorWorldPos_43B420`: no change. The `(const Fix16&)` cast reaches 0x408660 and sin/cos locals fix part 1, but then the arg copies are lost; best 0.55 < 0.564
- `Particle_4C` 0x53B670: no change (known stack slot / add-to-memory issue)
- `SCRCMD_STORE_CAR_INFO` 0x509180: no change. eax/ecx swap for pCar vs gStoredCar; four restructurings didn't move it

### Near-miss pass, batches K, L, M and Fable trial (2026-10-02)

- Matched: `CarPhysics::ApplyHorizontalEdgeNudge_55EF20` (`theta = field_58_theta + kAng180`), `Ped::UpdateStatsForKiller_46F720` (Ped* local, no Player* local), `get_skid_obj_type_55D490` (per-case returns, cases 0,2,1,3), `SmoothApproachAngle_405CE0` and `SmoothApproachClamped_4F75D0` (missing else branch, single `*curr += *vel` at the end), `Ped::ReactToAttacker_465B20`, `sound_obj::EnqueueRadioLocationPhrase_426E10` (local order mid_x, mid_y, halves), `Crane::ComputeHookPos_47E620`/`_47E730` (rotation written out), `Hud::ctor_5D6CD0` (ctor moved to the top of Hud.cpp), `CarManager::SpawnCarAtRoadDirection_444CF0` (u8 z, else-if chain with a pCar=0 local), `Char::SnapRotationToFace_54C090`, `Player::RestoreCarsFromSave_56A0F0` (SpawnCar inline with const Fix16& scale, u8 loop index, u16 model)
- `ChooseRadioEmitterForVehicle_57E6C0`: closer 94->49. Left: the found block of the search loops sits after the case 0 loop with `jae ret; jmp top`; for/do/goto/break variants failed
- `BonusTracker::ProcessBonusEvent_4320D0`: closer 69->12. Left: eax/ecx/edx swap in the inlined AddScore_41DC40

### Near-miss pass, batches N2, K2, M2, L2 (2026-10-03, partial)

- Matched: `sound_obj::ProcessType8_Crane_412820` (u8 loop + switch with `continue` cases, shared tail), `sound_obj::HandleTrainCabRollingFrictionSound_4143A0` (same shape as 4140C0), `CarPhysics::StepMovementAndCollisions_55E470` (indexed store)
- `sub_4F76A0`: closer 96->~35. Left: original keeps a separate success store + jmp per branch, ours tail-merges
- `sound_obj::ProcessOtherObjects_41F520`: closer (field_1_age u8, jle->jbe). Left: VC6 tail merging of identical case tails picks other blocks than the original
- `DrawScoreTable_4B5430`: closer 0.729->0.978. palette s32, `y = ypos + 40*i`. Left: ebx/ebp load order and a temp slot
- Matched (second part): `sound_obj::HandleAICarHornBeep_413D10` (`sound_event > 2` first, rate as one expression), `Frontend::GetNextUnlockedBonusStage_4B7360`, `PedGroup::CoordinateGroupCarEntry_4C9F00` (9.6f inline IsSwatVanOrBankVan_403BC0), `InitializeGame_4DA4D0` (restored global resets, 14-byte memset), `Bink::OpenSlot1_513560` (if/else FatalError, missing 5/6/5 format case), `CarPhysics::ScarePedsOnDrivingFast_559C30`, `CarPhysics::HandleGravityOnSlope_55AA00` (Fix16_Point local, cases break to one call), `TrafficSpawner::GetRandomTrafficSpeed_583750` (Fable), `SpriteTree::ctor_5C5E70` (definition order)
- `UpdateCarRadioAudio_57E220` (Fable): closer 6->1. Left: order of the 0x58 store in the 2nd sample
- `EnforceGearSensitiveMaxSpeed_562D00`: 0.699->0.944 (atan2_40F790 in the inline). Left: shared store at the end of the y clamp
- `GetLastUnlockedBonusStageCode_4B7800`: 0.312->0.530; `pistol_5DD860`: 0.721->0.931 (two Fix16_Point locals); `GetTaxiNear_457BF0`: 0.330->0.705 (MaxAbsDistance_42A6B0 calls Max_44E540); `GetPreviousUnlockedBonusStage_4B7120`: 0.239->0.432; `TurnTowardsAngle_54CAE0`: 71->61 (subtraction order fixed; original shares two add+normalize blocks)
- No change: `4174C0` (Fable; product reg ecx vs edx), `4C9B60` (register allocation), `43B5A0` (x' product sunk past the ypos calls), `GetSpeed_50E190` (since matched)
- Matched: `CarPhysics::ComputeCombinedCenterOfMass_559EC0` (`Fix16 m; m = f();`, one return expression)
- `ComputeScanlineIntersectionX_4F77D0`: 0.533->0.822, same restructure as 4F76A0. `SmoothApproach_4F7540`: 0.233->0.434 (9.6f statement order; left: clamp/delta tails merge differently).
- `Camera::ComputeTargetFacingAngle_4358D0`: no change. Original keeps the rotation in dx and adds kAng180 as a 16-bit add + jns; ours spills the Ang16 and uses lea. Operand order, s16 sum in operator+, rValue ctor, block local, shared helper all tried
- Fable worker, second list: matched `Sprite::IsTouchingSlopeBlock_5A1EB0` (9.6f inline `Map_0x370::IsGradientSlopeAt_466CF0` for the eight open-coded slope checks) and `BonusTracker::IsDeathCauseInGroup_432170` (if/else-if chain). No change: `HandleTrainStationSound_414710` (VC6 threads the failure `je`s to the else epilogue; early return, inverted if, goto all identical), `DrawPlayerStatsHelper_5D61A0` (original calls two Fix16(int) copies, 4369F0 and 4926F0; we link one), `Map_0x370::ClassifyArrowOnSlope_4E6190` (case 3/4 tails merging into 2/1 unexplained)
- `UpdateSteeringAngle_562560`: 0.496->0.857 with `GetLength_out_of_line_x_squared`. Left: GetTrailerAwareTurnRatio_55A100 called before the division
- `CanStepForwardWithRegionCheck_54ECB0`: 0.752->0.931 (case order 1,3,2,4 from the jump table, one shared check after the switch; fixed an inverted bit-0 test and `&= ~1u`). Left: shared return blocks in the other order
- `Bink::OpenSlot2_5133E0`: 0.443->0.838 (BinkOpen failure as the else). Left: `mov $2,%ebx` not hoisted above the `je`
- `Car::GetDoorWorldPosition_43B5A0`: no change; the explicit out-of-line y line (as in 407BD0) made it worse locally and did nothing inside RotateVector_41FC90

### Near-miss pass, batches O, P, Q, R (2026-10-03, partial)

- Matched: `Hud_CopHead_C_Array::DrawWantedLevel_5D0110` (inline DrawFigureScaled_4C71B0 rotation by const&, explicit pointer loop), `Object::ReleaseSubObjects_527F10` (field_C = 0 in each branch), `Crane::ComputeHookOffset_47E840` (RotateByAngle_40F6B0 with out-of-line Multiply/Add), `Object_3C::GetMovementSpeedAndAngle_521FD0` (Fix16_Point local declared at the top, out-of-line GetSpeedVector_52ADF0, file-local GetLength variant), `CarPhysics::ApplyMovementStep_560F20` (Ang16(s16,u8) by value)
- `ProcessType7_Weapon_42A500`: 111->28. Left: rate add reassociation and GetLoopStart arg load order
- `Ped::RecruitNearbyPeds_46E080`: 116->56. sub_4204D0 inline stays a comment (worse). Left: z stored in desiredCount's param slot
- `DoorData::Init_49C340`: 116->16 (flip flag is 0x3C00, old source had 0x2C00). Left: v8 stored before the tile load
- `Frontend::DrawCredits_4B7AE0`: draw_x u16. Left: case 0 jumps into case 1's tail; goto duplicates it
- `PickUpCar_47F930`: closer (car_info::IsTrailer). Left: EH epilogue copied into 3 exits
- `Ped::BusCustomer_AI_461290`: 134->41 (case order 38,35,31,34). Left: whole-function register rotation
- No change: `571A30` (shared ret block placement), `51F210` (register allocation)
- Matched: `Sprite::RotatedRectCollisionSAT_5A0380` (inline budget: last point via out-of-line ProjectOntoAxis_5A5AA0/GetNegatedAngle_5A26E0), `Car::UpdateTrainCarriagesOnTrack_4413B0` (logic fix, carriage positions chain), `Object::NewObj3C_528130` (file-local GetLength, block-scoped Ang16 local for the atan2 result)
- `ExplosionPool::FreeLowestPriority_543690`: 113->12. `Sprite::MinDistanceToAnySpriteBBoxCorner_5A22B0`: 116->4 (only the first Abs inline, the others out of line; KeepMin helper). `Ped::AttackTargetStateMachine_46D460`: closer (declaration order). Left: shared `b11 = false` block placement
- Matched: `Object::ShouldCollideWithSprite_525370` (gotos to nested ifs, case 12/13 sub-chain), `Object::SetMovementVector_5224E0` (file-local GetLength, Fix16_Point declared before the if), `CarPhysics::HandleWorldCollision_55FD00` (`Fix16 damage; ... = damage = call()`, particles through a const& inline)
- `TryCreateRoadblockAt_577370`: 113->30 (implicit u8->Fix16 is the out-of-line FromInt_45C4E0; separate case 3/4 bodies). `Char::TurnToFreeAdjacentFace_54C3E0`: 116->59 (also fixed which local is passed per branch). `CanStepForward_54FEC0`: 136->32. Left: return block merging
- Matched: `CarPhysics::UpdateReferencePoint_563460` and `UpdateCenterOfMassPoint_563350` (rotation written out, out-of-line y line, `throw()` on the out-of-line Fix16 copies), `Sprite::FindOverlappingBoundingBoxCorners_5A0150` (HalfWH written out), `Ped_List::FindClosestPedInViewCone_4713C0` (by-ref MaxAbsDistance, re-read pIter->ped)
- `Object::HandleImpact_528E50`: 119->99 (case 1/2 fold into the shared PoolGive tail elsewhere)
- No change: `446530` (x/y/rotation loaded before the train check)
- Matched: `CarPhysics::ComputeSlopeCorrection_55AB50` (switch with returning default instead of a goto into a case)
- `CarPhysics::ApplyDriveForce_5615D0`: no change; only the two `Fix16_Point()` ctors called out of line (inline budget)
- Matched: `Hud_Arrow::UpdateTargets_5D0620` (file-local GetLength with kFpZero_7064C0), `ExplodingScore::DrawNumbers_596C90` (private out-of-line copy of 9.6f inline 4B90E0), `CarAI::UpdateDrivingAI_452DF0` (kF16Zero_677B90 in a file-local GetLength), `Object::ResolveCollisionWithPed_5229B0` (and the out-of-line `Fix16_Point::Negate_40ACB0`, now emitted and verified)
- Closer: `GetNearestZoneOfType_4DF240` 185->28, `CarAI::CheckRoadAhead_448770` 186->60, `RectHitsDiagonalWall_4E11E0` 175->~12, `UpdateCarRadioAudio_57E220` (distance store order)
- No change: `4320D0` (Fable: eax/ecx/edx roles in the inlined AddScore_41DC40), `5238B0` (goto-shaped layout), `446530`
- Matched: `Ped::SetObjective_463570` (one call after the switch, case order from the jump table), `Ped::SpawnWeaponOnDeath_45E080` (one SetO8Timer after the switch, direct cam field reads, electro_batton case in enum order)
- `NormalizeSafe_442AD0`: 170->52 (two inline length variants with the original's out-of-line calls). Left: stack packing (0x20 vs 0x28). `IsSpriteInView_435630`: 188->134. `tank_main_gun_5E10E0`: 181->95 (left: EH state 3 around the offset+pos temp)
- Fable, closest leftovers (no matches): `57E220` now 1 line, the `mov $0x81020409,%eax` load scheduled after the div; only `operator=` on a member is a barrier (a temp, a local or a static inline helper are not). `5A22B0`: corner.y load scheduled above the xd subtraction. `543690`: lea temp register swapped between the two returns. `4320D0`: AddScore_41DC40 register roles unchanged by every variant. `49C340`: 10.5 doesn't hoist the tile-idx load above the v8 store (9.6f and ours do). `4B5430`: param load order and the const s32& temp slot. `562D00`: VC6 duplicates the y-clamp store + epilogue. `54ECB0`: the original keeps `return true` inline after the range check and one shared `return false` at the end; VC6 merges identical `return false` tails into the first earlier identical block but not a later `return true` into an earlier `mov $1,%al`
- Matched: `Ped::FollowCarOnFootWithOffset_46A350` (Ang16 -=, repeated expression instead of a Sprite* local), `sound_obj::ProcessType6_CollisionSoundQueue_413760` (goto loop as a for loop, `p88->pool[i].x` reads), `ExplodingScore::DrawSingleNumber_597100` (Camera local, one-case switch, ProjectWorldToScreen_4B90E0 with a scale local), `Weapon::car_mine_5E2550` (Fix16_Point at the top, `p += get_x_y_443580()`, GetHeight_447E10 getter)
- Closer: `FindUsableCarDoor_467090` 182->76, `Type_10_HandleCarSkidSound_418940` 183->98, `ShowJunctionIds_588620` 190->111, `Char::UpdateImmobilized_5520A0` 115->26 (logic fix: the electrocuted >100 check is outside the net if/else), `4E1520` 162->48
- No change: `539040` (all 5 Particle_4C jitter originals build `Fix16(rng(3)-1)` as `movswl; add $0x3FFFF; shl $0xE`, ours `shl; sub $0x4000`), `5406B0` (needs out-of-line Fix16(0) ctors with an object with a dtor alive)
- Matched: `Car::UpdateAttachedToSprite_443360` (logic fix: the rotation uses pSprite->field_0, not rot; out-of-line Multiply/operator+ rotation)
- Closer: `Ped::CallPoliceCar_469FE0` 0.313->0.608, `SetObjective2_463830` 185->151 (left: VC6 copies the call + epilogue into each case, original shares one tail)
- `RectHitsDiagonalWall_4E11E0` (~12 lines): only `return 1` jumping into the shared EH epilogue is left, same unexplained case as `Start_NetworkGame_5E5A30`
- No change: `46F1E0` (original tests the angle with jns right after the 16-bit sub/add)
- `EmitElectricArcParticle_540320`: 202->21 (explicit Multiply/Negate rotation, block scope). Left: one operand order in MultiplyByFix16_401CB0
- Matched: `Car::TrySnapCarToNearestDrivableRoadAndDriveForward_445EC0` (params modified in place, pos_z declared at the call), `Object::ResolveCollisionWithObject_522710` (Fix16_Point results declared up front, Negate_40ACB0 out of line, angle += through an Ang16& + Normalize_406C20), `Train::UpdatePassengerAI_578390` (new global gTargetCarDoor_6FF1D8 as the loop counter, inverted field_1818 test fixed)
- Closer: `ApplyImpactForcesAndDamage_55FA60` 205->19 (left: three return tails should jump to one shared epilogue), `PoliceCrew::HandleChaseInCarObjective_575310` 233->49, `PathFinder::ComputePath_554AB0` 216->48, `Hud_UnderRoofArrowMarker::Update_5CF730` 225->60, `ApplyCarVelocityCameraOffset_436200` 233->119
- No change: `4B0220` (5 KB of stores, register rotation everywhere), `521890` (ours hoists pPlayerIdx into ebp), `5DDA70` (rotation in %bx), `57DF10` (original keeps the restart tail unmerged)

### Near-miss pass, batches AA-AE (2026-10-03, partial)

- Matched: `Sprite::ShowHorn_59EE40` (Fix16 from `(s32)(x/(f32)(u32)width*640)` like the other Show* functions, not `Fix16(f32)`), `sound_obj::HandleCarEngineSound_4157C0` (gotos removed; separate per-path `Round(...)+25` statements, which VC6 tail-merges into the shared div/mul code like the original)
- Closer: `Explosion::EmitExplosion_18_33_541D60` 306->35 and `EmitExplosion_19_32_542060` 279->20 (else branch first, PolarToCartesian written out with the second multiply as out-of-line `Multiply_408680` because of the inline budget; left: register rotation), `HandleCarTireScrubSound_418720` 261->4 (u8 volume, structured ifs, `field_AC > 0`), `StabilizeVelocityAtSpeed_562910` 0.41->0.96 (9.6f inline `MultiplyByFix16_49E3A0` as `*=` by reference, `RotateVelocity_562C20` on Fix16_Point_POD)
- Matched: `Char::UpdateStandingStill_551CB0` (both block lookups call `GetBlockTypeAtCoord_420420`/`GetBlock_4DFE10` in each branch; the seven `z == N` tests compare raw `mValue` to stay inside the inline budget; cases 8 and 9 as separate identical bodies), `PedManager::PedManager` 0x470650 (sprite setup and statics restored, implicit conversions for `set_xyz(0,0,0)`, `__forceinline` on the pool ctors because of the budget), `Hud_PauseScreen::DrawPause_5D63B0` (pass a u32 where the original calls the `Fix16(u32)` copy 0x4926F0)
- Closer: `SelectObjectImpactSound_413120` 0.35->0.99 (two switches inside `if (model <= 110)`), `fire_truck_gun_5E0E70` 241->15 (out-of-line rotation helpers, `Add_40AC50`, Fix16_Point locals before the field_24 store), `SpawnSkidSegment_55D200` 0.23->0.84, `Draw_59EFF0` 0.75->0.92, `PoliceCrew::State6_ShutDown_574720` 410->119, `army_gun_jeep_5E13E0` 0.43->0.55, `FindBestTargetPed_466BF0` 0.31->0.43, `HandleCarDoorSounds_4182E0` 0.15->0.33, smaller gains in `4410D0`, `561E50`, `561380`, `5D8A10`, `4672E0` (path switch fix)
- No change: `46EB60` (rewritten without gotos, regalloc left), `5E5A30` (shared EH epilogue)
- Matched: `Ped::CarThief_AI_45FF60` (case order 0, 35, 31, 36, 1; Kill written out at each site; inline bus model compare; `*(xd > yd ? &xd : &yd)` instead of `Max_44E540`), `Sprite::FindCollisionIntersectionPoint_5A2710` (logic fixes: restore paths use the saved angle, second-half corners from pOther, bOutSideSelf/bOutSideOther were swapped; one named result; `GetBoundingBoxCorner_562450` moved to CarPhysics.cpp)
- Closer: `ProcessPedImpact_560B40` 0.26->0.95 (left: an EH state around the negated temporary; `throw()` on `operator/` removes it but breaks `ResolveCollisionWithObject_522710`), `EmitExplosion_18_33_541D60` 306->35
- No change: `59EB30` ShowId, `465D00` IsPedAThreat (register rotation)
- Unverified data: `kDefaultPedOffscreenDespawnTime_61A898` now defined with initial value 40, a guess (marked TODO in Char_Pool.cpp)
- Matched: `Hud_CarName::DrawCarName_5D4A10` and `Hud_Brief::DrawBrief_5D3B80` (the y/x positions passed as u32, so the call goes to the `Fix16(u32)` copy 0x4926F0), `CarPhysics::UpdateWheelSkidEffects_55DC00` (SpawnSkidSegment param by value, a temporary per call with an EH state; assign rather than init for the inline ApplyScale results), `Ped::FollowTargetStateMachine_46AC20` (`RegulateVelocityByRef_433970`: a by-reference argument stops VC6 tail-merging inlined calls with different arguments), `CarAI::DoShortcutsUsingJunctions_447970` (u8 x/y/z locals, `(u16)route_pos`, if/else per case, 9.6f `ContainsPoint` 0x40CEE0 used)
- Closer: `EmitExplosion_20_542340` 239->20 (timer > 8 branch first, cos product through `Multiply_408680`), `DrawPlayerNames_5CFE40` 247->172 (WorldToScreen_40CFC0 written out), `DrawDigitsRightAligned_492260` 246->198, `CarThreadTriggers::CheckThreadTrigger_5C8780` 250->229, `DrawPlayerStatsHelper_5D61A0` (Fix16(u32) for the text x), `GetNearest{Horizontal,Vertical}EdgeToCoordinate` 5A0A70/5A1030 (one reused diff local)
- Still unexplained: in `DrawDigitsRightAligned_492260` the original re-tests `c != '0'` and `idx == 8` after the `idx == 8` branch where ours threads the jump (`DrawDigitsLeftAligned_492430` matched by re-reading `field_9_str[idx]` at each test); `5CFE40` tests only `al` of `IsCoordsPosVisible_435A70` (bool return?); `5C8780` case 4 keeps three calls jumping to a shared compare where ours merges them
- Matched: `Car::CanCarCollideWithSprite_43AAF0` (u16 flag locals; `if (pSprite) {...} else {null case}`; the first type test reads `field_30_sprite_type_enum` directly, not the shared local; model 182 rather than `rocket_bullet_128`), `Ped::PullDriverOutOfCarStateMachine_46B2F0` (u8 loop index declared before pCar, which puts it in memory and pCar in ebx; split sub/Abs statements; `SetMaxSpeedByRef`)
- Closer: `ComputeCarMassAndInertia_454410` 339->147, `GetNearest*EdgeToCoordinate` 325->150 / 327->142, plus `55AD90`, `5A1490`, `4E1A30`
- Logic fix: `RobbedDriver_AI_461630` tested `field_140_stolen_car` the wrong way round and could dereference null (diff count unchanged; zero register is ebp in the original, ebx in ours)
- No change: `SpawnCabAndTrailerHelper_408370` (call sequence now identical, but the two extra destructible locals needed for EH state 4 use up the inline budget so the first `+` goes out of line)
- Closer: `Ped::Reset_45AFC0` 0.02->0.80 (b0/b1 cleared first, `field_130 = -gPedAng_6787A0`), `UpdateChase_44E0C0` 0.41->0.94 (logic fix: the found tile is converted with `Fix16(u8)`, the old code stored raw bytes; `if (v == 0) ... else if ((u16)v > 0)` gives the `jne`/`jbe` pair), `UpdateZPhysics_55AD90` 0.25->0.82 (one commented goto into the shared `zpos = cp3` block; `/=` reloads the field), `PointInsideRotatedBounds_5A1490` 0.40->0.42, `Particle_4C::sub_538060`
- Not committed: `MeleeAttackStateMachine_46B670` has a logic bug (the punch-to-death path falls through into `b5`/`Set_F250(18)` after the mugger block where the original returns). A rewrite fixes it but the diff grows 422->440 because one mugger block gets tail-merged
- No change: `MakeTrafficForCurrCamera_5832C0` (original multiplies with width loaded first into edx; ours ends up 2 bytes short)
- Systemic: the missing EH state around binary `operator-` (0x40AC80) temporaries was fixed by giving `operator-` an inline body (see matching_quirks.md); `ProcessPedImpact_560B40` still has one around the `Negate_40ACB0` temporary
- Closer (Fable): `Map_0x370::SpriteHitsBlockFacesInArea_4E1A30` 366->40 (the hit-test arguments were wrong: x+1/y+1 face coordinates, and a u32 first argument for the Fix16(u32) copy), `Car::SpawnDamageFireEffect_43B870` 0.20->0.82 (logic fixes: both x/y scaled after the switch, case 2 condition, default uses the raw argument), `ProcessGroundCollisionAndSurfaceType_55B970` 0.26->0.47, `Particle_4C::sub_538060` 0.44->0.55 (position/rotation logic fixed)

### Near-miss pass, batches AJ-AN (2026-10-03, partial)

- 0x5349D0 `Garage::GaragesService_5349D0`: MATCH. Index locals and the `Fix16_Point car_pos` declared at the top (EH state 0 at entry), inlines `Door::CloseDoors_476A30`, `CarPhysics::StopMoving_4895D0`, `Garage::Reset_489650`, u8 collision flag, `field_44` u32. The corner checks return through separate inline epilogues, done with a goto.
- 0x561970 `ComputeEngineTorque`: closer 572->543. Out-of-line torque helpers, gear order inverted, logic fix (half thrust was added twice). Left: inline budget (gear 1 multiply goes out of line) and tail merging.
- 0x550F60 `GetNextRotationToward`: closer 576->513. Unused `Ang16(&Fix16,0)` from 9.6f, case 0 is a nested switch. Left: register/slot choices.
- 0x542E30 `state_22_23_24_25`: closer 595->439. Left: the original runs out of inline budget in cases 2/3 (out-of-line Ang16 ctor 0x409300).
- 0x4E5640: closer 596->464. Static inline GetLength/PolarToCartesian with out-of-line helpers. Left: Fix16_Point_POD ctor out of line (inline budget).
  Round 8 (480, skeleton 9): with `Fix16_Point_POD()` forced inline (header experiment only) it's 275 and
  skeleton 7, and the rest of the skeleton is only the shared `xor %al,%al; jmp epilogue` for `return 0`
  (ours copies the EH epilogue into the last `return 0`). A `result` local with `break`s gets the skeleton
  to 5 but spills `result` (313). Not committed: none of these frees the ctor. ToInt -> raw shifts,
  `__forceinline` on the GetLength/Polar helpers, `set_xyz_lazy_inlined_420600`, moving `pos_diff`, and
  initialised `vec_x/vec_y/ground_z` all keep it out of line.
- 0x498DA0 `read_input_device`: closer 461->356. `acquire_input_device_498730` is a thiscall member, Poll() not Acquire(). Left: zero register held across the whole function.
- 0x422B70 `ProcessPed`: closer 445->165. Case order from the jump table, case 26 falls into default. Left: ebx vs ebp allocation.
- 0x539890 `UpdateCircularBurst_state_5`: closer 0.543->0.769 (5384C0 shape). Left: identical cases 4/5 not cross-jumped.
- 0x53E450 `EmitBloodBurst`: closer 0.148->0.495. Source bug: `rng(50) + 25` was missing.
- 0x53F060: closer 489->464. Source bug: the loop rotation must use `angle_2`.
- 0x53D260 `Particle_4C::PoolUpdate`: closer 0.49->0.885. Case order, lazy set_xyz/set_z inlines, missing `|= 4`. Left: constant 1 kept in bl by the original.
- 0x5D0850 `Hud_Arrow::UpdateScreenPos`: closer 0.678->0.772. Note: compare_target_asm maps a value to 0 here, so its ratio is unreliable for this function.
- 0x53F4C0 `ParticleManager::EmitFlameStreamSegment`: closer 0.414->0.533 with `RotateByAngle_MixOOL_40F6B0` (`y * sin` inline, rest out of line). Call sequence now identical. Left: frame 0x34 vs 0x4C, EH state at entry 1 vs 4, esi/edi swapped.
- 0x461A60 `Ped::UpdateFacingAngle`: no change. The original lays cases out 2, 3, 1, 7, default with case 3 reusing case 2's atan2 tail; ours merges them into case 1's tail.
- 0x5E4EE0 `WindowProc`: MATCH. `switch((u8)wParam)`, (u8) casts on Bink BOOL results, locals moved to function scope.
- 0x53A280 `Particle_4C`: no change. The original enters EH state 2 after `Remove_477B00` (two more Fix16_Point locals); adding them makes our build call the Fix16_Point ctor out of line. The original also repeats the `type == car` compare (inline `AsCar_40FEB0`), which ours folds.
- 0x4482C0 `CarAI`: closer 0.287->0.691. Source bugs: the loops must move the probe sprite, and the flag clear is `&= ~0x80`. gotos rewritten as early-out and loops.
- 0x541850 `TimerAfter50Handler`: closer 0.275->0.351. Source bug: rect left/top were `r - x`/`r - y`.
- 0x55F3B0 `ComputeLineLineIntersection`: closer 0.101->0.354. Out-of-line operators, `DotProductOOL_49E500`, three Fix16_Point locals up front (EH state 2).
- 0x5620D0 `CalculateRearWheelForce`: closer 0.234->0.933. `Fix16_Point(Fix16(0), y)` and v25 up front (EH state 1), uninitialised locals declared in the order the default path loads them, helpers `GetLength_inline_5620D0` and `MultiplyByFix16_inline_5620D0`. Left: `v25.x *= stability` register form and the `(6FE228 - len)` schedule; any extra inline in the tail pushes GetLength's `y*y` out of line. Permuter best (0.715) was worse than the hand version.
- 0x5DDFC0 `throwable`: 0.470->0.485. The `a4 == 96` branch jumps to the shared "thrown" reload block with a goto (the original's LABEL_36). Left: ours keeps 0 in ebx, the original keeps 1 in bl.
- 0x53E860 `Fix16::DivideInt_53E860`: MATCH. Out-of-line copy of `operator/(const s32&)`, guessed from its size by batch AJ and verified once the target asm dump included it.
- Batch AJ (g1), all closer: 0x53FE40 `EmitImpactParticles` 596->416 (`RotateByAngle_40F6B0_all_out_of_line`, normalizing copy via 0x409300, also got the `Fix16_Point_POD` ctor inlined again), 0x524630 `IntegrateHorizontalMovementAndCollisions` 603->501 (division branch first, `PolarToCartesian` written out), 0x5D7EC0 `DrawFigure` 603->519. Permuter runs on 5D7EC0 only found statement deletions (rejected).
- 0x5D2AB0 `Hud_Pager::DrawPager`: MATCH (Fable). Early return on `timer < 0 && !counter`, then `timer >= 0 && counter` / `timer >= 0` / else instead of the goto (VC6 folds the second timer test on the fall-through edge only), `v10 / 2` signed instead of `>> 1`, x through the Fix16(u32) ctor.
- Batch AL (g3), closer: 0x442D70 `TrainUpdate` 481->338 (case order 2/1/3/4, `Abs_negate_out_of_line`, out-of-line const `operator+` for high_z in cases 2/1/3 but inline in case 4, u8 car index), 0x416260 `Type_1_6` 455->165 (if/else without gotos, single `return 0`), 0x5283C0 `TickObject` 464->412 (case order from the block layout, `!obj_type` first), 0x5DE4F0 `Weapon::TraceBeamToHitTarget_5DE4F0` 467->254 (behaviour fix: the first `DrawElectricArc_5DE910` argument is the owner's sprite position, not the target's). 0x45E4A0 `StartCrossingRoad`: no change (about 0.22), permuter 418->408 not applied.
- 0x579CA0 `PublicTransport::BusesService`: MATCH. Road type neighbour checks take u8 coords; North/East call `GetBlockOrNull_452980` while South/West inline `get_block_42A850`; u16 loop counter; the lead carriage is read again for the first driver check so the driver pointer is reloaded.
- Batch AO (g5): 0x451980 `ReactToNearbyCar` 0.382->0.557 (`MaxAbsDistanceOOL_42A6B0`; the original tests `flag1` twice, so probably two `if (flag1)` blocks), 0x5D8470 `DrawTexture` 0.207->0.672 (one Fix16_Point up front for the EH frame, `| 0x20000` was missing; permuter supplied a store order), 0x5DF270 0.135->0.199 (`Fix16_Rect::ComputeShockPrism` by value, duplicated angle check). No change: 0x465270 (constant registers; permuter gains were noise or a dropped `else`).
- Batches AP/AQ/AR (stopped early on the usage limit):
  - 0x5E2940 `Weapon::car_smg`: 0.287->0.997 (4 diff lines) with `RotateByAngle_40F6B0_out_of_line` for both points. Only the EH entry state is left (original 4, ours 3): an unused `Fix16_Point` up front gives 4 but changes the inline `+` registers (0.925). Matched later (slow pass) with the permuter: an unused 5th `Fix16_Point` for EH state 4, `Ang16` declared first with `gun_offset_x`/`gun_offset_y` at function scope, and an `Ang16` copy temp before the first flamethrower spawn.
  - 0x460820 `Ped::TaxiCustomer_AI`: 0.230->0.824. `switch (objective)` cases 35, 31, 0; `MaxAbsDistanceByRef_42A6B0` in case 0 with `pSprite->GetXPos()` (permuter); branch inversions; `break` for shared-epilogue exits. Left: then-block placement (VC6 cross-jumps the duplicated `ResumeAIDriving_43AF40` tail) and three register choices.
  - 0x538AC0 `UpdateObjectBeamLink_state_38`: 0.147->0.426. Out-of-line `DivideAssign_539F90`/`Multiply_408680` freed enough inline budget that the `Fix16_Point_POD` ctors inline again; sixth point local up front (EH state 5).
  - 0x5538A0 `HandleCarImpact`: 0.135->0.536. Nested if/else in block order, file-local GetLength; `Ang16 tanVec; tanVec = ...` fixes the frame (permuter). Left: per-branch epilogue copies where the original shares one.
  - 0x5DD290 `shotgun`: 0.242->0.346. `word + ped_rotation` order. Left: a 16-bit `add %bx,%di; jns` vs our `lea`+`test`.
  - 0x46E380 `SpawnPedestrianAt`: no change. The original splits the shared tail between the two halves of case 4.
  - 0x5DFB60 `Weapon::ChainShockTargets_5DFB60`: 294->255 lines. One `SetRect` with a ternary width, velocity copied as a struct.
  - 0x4645B0 `Ped::CalcApproachPointNearTargetPed_4645B0`: 718->438 lines. Each case of the first switch does its own polar step and adds.
  - 0x54B8F0 `ContinueMovementAfterCollision`: 0.241->0.371. Behaviour fix: `field_24 = 2; field_40_rotation = field_28;` were missing after the 180 degree turn.
  - 0x53E970 `GunMuzzelFlash`: no change (EH state issue; our `vel` calls `Fix16_Point_POD()` out of line).
  - 0x452060 `CarAI::ScanAheadForObstacles_452060`: 0.31->0.81. Out-of-line cosine (and in the last two rotations sine) multiplies, `Normalize_406C20` on the angle sum, a bogus `f10 * 4` removed (table index scale), `field_24_bf` bitfields, locals assigned after declaration, gotos replaced except one shared `react:` switch that four checks jump to. Logic fix: `ReactToNearbyPed` runs when bit 0x80 is clear.
  - 0x45D000 `Ped::HandlePedHitByObject`: no change. 10.5 inlines all of `IsPedAThreat_465D00` (itself a WIP), so that has to match first.
  - 0x5620D0 `CalculateRearWheelForce`: 0.715->0.976 (the earlier 0.933 was not reproducible). The function hits the VC6 inline budget: the `Ang16` ctors and `y*y` get outlined. Fixed by building the tail by hand, with `Normalize_406C20` in a block scope, `y*y` written out (`__allmul`), `v` declared up front, and `6FE340*6FE228`.
  - 0x460820 `Ped::TaxiCustomer_AI_460820`: no change (0.824). What's left is register allocation in the Fix16 compares (lhs in ecx, constant in eax), plus the Max>2 else block placed after the `ret`. The permuter's only gain removed the `pTargetObjCar_` load, so it was rejected.
  - 0x5504F0 `Char::state_1`: 0.567->0.825. Logic fixes (`b3` set when negating velocity, electrified check vs state 15), `Ang16(a+b,(u8)0)` for the inlined Normalize, u8 tile args to `CanReachTile_550090`, `MaxAbsDistanceOOL_42A6B0`, offset math inside the `set_xyz_lazy` call. Left: the original keeps 0 in ebp throughout.
  - 0x53BAC0 `Particle_4C::sub_53BAC0` (0.31), 0x4661F0 `Ped::sub_4661F0` (0.34), 0x448CE0 `ManageTrafficCarDirection` (0.31), 0x44D1D0 `CarAI::DetectCarAhead_44D1D0` (0.11): no change, these need rewrites rather than tweaks (block layout or frame differ from the start).
  - 0x5CBD50 `EmergencyCrew::UpdateStateMachine`: MATCH. `if (v36) {...} else {dead}` block order, a shared u8 index counter and a reused flag variable fix the stack slots, new `MaxAbsDistanceNegOOL_42A6B0` (out-of-line `Negate_4086A0` for x), a missing `kFpFour_706148` compare.
  - 0x4626B0 `Ped::StateMachineTick`: MATCH. Restructured without the IDA gotos (if/else layout, u16 local, `return 0` last); one goto kept to the shared final `Deallocate` block.
  - 0x4AD140 `Frontend::DrawMenu`: MATCH. A missing call to `Frontend::sub_4B7D60` (added as STUB), u8/u16 field types, u16 palette param on `DrawTextFixedWidth_4B78B0`, block-scoped locals for the frame size. Also matched 0x4B7E10 (thiscall, not static stdcall; u16 font param).
  - 0x447D40 `CarAI::TrySetTargetDirectionFromArrows_447D40`: 0.146->0.415. Angle copied to a local at entry. Left: VC6 cross-jumps shared call tails in ours that the original keeps duplicated.
  - 0x523BF0 `IntegrateMovementAndCollisions`: 0.352->0.465. Logic fix: the loop saves the previous xyz/angle; radius halved once; a second `Fix16_Point` local (EH state 1 at entry). Left: `this` kept in a stack copy, `__allmul` in the halving loop vs our imul.
  - 0x54CC40 `Char::ApplyMovement`: MATCH. Outer switch in up/right/down/left order and octant case groups in the order of the jump-table targets; past the inline budget, so every polar step goes through a helper calling `Multiply_408680`, plus `Divide_436A20` and the out-of-line `operator+`.
  - 0x54A530 `HandleGenericCollision`: 0.358->0.339, kept because it fixes the logic (compare against `kAng180` not `kAng90`, cascade nested the other way, missing `field_2A == kAng90` branch); the call sequence now equals the original, the rest is frame and registers.
  - 0x54EF60 `CanStepDiagonal`: 0.532->0.587 (permuter). Left: the original keeps `sprite_zpos` in ebp and pushes the direction constants as immediates.
  - 0x545AF0 `CarDoorAlignmentSolver`: 0.077->0.249. Left: the first inner case sits before the else block; temporaries reuse dead argument slots.
  - 0x4B3170 `Frontend::ChangeMenuPage`: 0.223->0.295. Both switches became one else-if chain (the original has no jump table). Left: the 2||11 (DEAD/QUIT) body is placed at the end in ours, inline in the original; frame 0x100 vs 0x108.
  - 0x44A1F0 `CarAI::FollowRoadDirection_44A1F0`: 0.448->0.573. Angle compares as `Ang16(a.rValue ± b.rValue, 0)` so Normalize inlines. Left: register allocation of the three kAng0 copies; the permuter's gains changed behaviour.
  - 0x546360 `Char::UpdateAnimState`: 0.108->0.117. Separate `case 1`, `s8`/`u8` locals. Still far.
  - 0x469060 `Ped::GotoAreaByAnyMeans`: no change. All four MaxAbsDistance sites use out-of-line `Abs_436A50`; switching to `MaxAbsDistanceOOL_42A6B0` fixes those blocks but shrinks the frame 0x24->0x20 (0.348->0.253).
  - 0x54DDF0 `Char::state_0`: no change (0.459 without WIP_IMPLEMENTED), diffs spread over the whole 3.7 KB.
  - 0x554110 `PathFinder::Internel_CanMoveDiagonally`: MATCH (fable). A flat if chain, `IsGradientSlopeAt_466CF0` on the SW/NW branches, the `yd == 1` branch first, negations written `f() ? false : true`.
  - 0x5C1D00 `TrafficLight::Init`: 0.410->0.557. Logic fix: two loops did `h++` instead of `i++`; s32 countdown counters. Left: register allocation.
  - 0x41AB80 `sound_obj::ProcessActiveQueues`: 0.265->0.353. Doppler logic fix (old distance passed, new one stored, both truncated); `sound_0x68` fields 14/20/30 u32. Left: register allocation.
  - 0x44AF00 `CarAI::AlignToLaneCenter_44AF00`: 0.189->0.265. Logic fix: lane offset was `x - x`. Left: `Ang16 a - b` is a 16-bit `sub` from memory in the original.
  - 0x4E1E00 `Map_0x370::CanSpriteEnterTile`: 2022->2018 diff lines. `!gSprite || Check()` for all 23 checks gets the size right but VC6 then shares one `return 1`; the original also uses two copies of the Fix16 int ctor (`FromInt_4369F0`, `FromInt_4926F0`).
  - 0x4626B0 `Ped::StateMachineTick` (fable): one goto kept, the null-ped-group exit into dummy_3's last `Deallocate` block; no structured spelling produced that forward jump.
  - 0x43F130 `Car::HandleCarHitByObject`: 0.130->0.090 by the ratio, kept because the frame (0x118), EH numbering, compare-tree case order (128/138, 10, 194, 210, default, 265, 198) and the first case's calls now match; the ratio sees one big hunk either way. New inline `const Fix16_Point&` overload of `AccumulateDamage_43DA90`. Left: damage in ebx, RotateByAngle operator variants, tail merges.
  - 0x5A3550 `SpriteShape::UpdateRotatedBoundingBox`: not attempted (>2 KB, ratio <0.04).

## x87 scheduling pass (MapRenderer)

- 0x4F4190 `Set_UV_4F4190`: **MATCH**. Products summed as `Edge01*a1 + Edge03*a2` (right operand
  first), u/v converted through `f32` locals (a rounding node that moves `fmuls` after the index load).
- 0x4FFD90 `FrameProfiler::DrawProfileHistory_4FFD90`: **MATCH** (see its section).
- The Draw*Sided* / ProjectVert cluster: still unexplained. All VC6 builds (RTM to SP6, Processor Pack)
  give the same code, about 150 helper and call-site variants scored over every MapRenderer WIP: details
  in matching_quirks.md, "Still unexplained".
- Round 5 (tu_harness counts on c783089, total over all MapRenderer WIPs 1246 -> 1235):
  - `ProjectVert_4EB940` is a `MapRenderer` member (thiscall that ignores ecx): every original call
    site does `mov %ebp,%ecx` first. Made it a member: 4EAF40 -4, 4ED290 -4, 4F0420/4F1660/4F33B0 -1,
    no MATCH changed. 4EB940 itself unchanged (11).
  - Address order says Top/Bottom/set_vert/ProjectVert are inline functions whose out-of-line copies
    follow the first function that called them out of line: 4EAD90/4EAE00/4EAEA0 sit right after
    DrawLeftSide_4EA390 (which calls Top/Bottom out of line twice each), 4EB940 right after
    DrawRightSide_4EAF40 (its only out-of-line caller before it).
  - DrawTopSide_4EBA60 (MATCH) inlines the same Top: every Top body change breaks it (compound `+=`,
    x copy, u32 centre locals, z line first), so the helper body is settled and the cluster cause is
    in the caller or TU context.
  - No effect on draw_left/right/top/bottom: named x/y locals (either order), `Fix16::Add_ref` or other
    add forms for every sum, swapped sum operands, inline MapRenderer members PVTop/PVBottom/PV called
    on this (cluster same, 4EA390 +67), `#pragma optimize("a"/"w")` around draw_left, /GX-.
  - 4EB940 y line: u32 local, `(f32)` cast, operand orders, local camera pointer: no effect. Plain x line
    (no `tmp` block) +2, body = `gVertProjector.ProjectVert_46BC70` +55.
  - ProjectVert_46BC70 signature: const refs no effect; by-value x/y or z break 4EBA60.
  - Adding member declarations to `MapRenderer` (3-9 dummies) flips `lea (%eax,%ecx)` operand order in
    4EF880/4EF520/4EEE60/4EFDB0 (+1/+2): register tie-breaks depend on the class's symbol table. No
    x87 order moved.
  - What differs, concretely (draw_left): site 1 Top (x temp and the u32 temp share slot 0x18) the
    original stores the dead zero hi dword of the x conversion after `fmul`, ours before `fildl x`, and
    the y one right after the x `fiaddl` (ours just before the y `fiaddl`); site 4 the original hoists the
    next statement's `mov 0x28(%esp),%edi; xor %eax,%eax` above `fstps x`, ours waits for the y temp store.
    4EB940: the original pops ebx/ebp/esi/edi between the y line's x87 ops and reads the temp as
    `fiaddl (%esp)`; ours pops after `fiaddl` (VC6 can do it: ProjectVertTop_4EAE00 does).

- Round 6 (14aa33a and after): 14aa33a matched 4EE130, 4EEE60, 4EF520, 4EF880, 4EFDB0, 4F3C00, 4F4250,
  4F4600, 4F49B0 and 4F4D60 with VertProjector2 (paren no-op nodes that move the 81-node window breaks).
  Then:
  - **MATCH** 4EC450, 4EC7A0, 4ECAF0, 4ECE40, 4EEAF0, 4EF1C0, 4EFB20, 4F0030 (2 lines each before). The
    VertProjector2 y lines convert through an `f32` local (`Fix16ToF32_Rounded`, a free inline so it costs
    no inline size). That puts the no-op node between `fildl` and `fmuls` instead of after the `fmuls`,
    with the same node count. regsearch showed two kinds of misses: six needed exactly one more node in
    the first full window (limit 79), and 4EC450/4ECE40 couldn't be fixed by any window limit (the
    rounding-node delay). The Top y line fixes 4EC450/4EC7A0, the Bottom y line fixes the other six, and
    the ten earlier matches don't change. With the local written in the helper body, Top/Bottom grow
    146 -> 152 and draw_left_4F3C00 & co. (budget ends at exactly 0) call Top out of line.
  - **MATCH** 4EA390. In the Draw*Side functions ProjectVert_46BC70 loads `field_60` before x/y. That
    needs the field_60 conversion to be the heavier subtree, which `Fix16ToFloat_Paren` (`((v / 16384.0f))`,
    a free inline) does. Operand order (`f60 * x`) makes no difference, and parens in the body break
    4EA390's budget (80 -> 398). The slopes load x first, so they now use a plain copy,
    VertProjector2::ProjectVert_46BC70. 4EBA60 is still a MATCH.
  - ProjectVert_4EB940 made a `MapRenderer` member again (the original does `mov %ebp,%ecx`): slopes
    -2/-8/0/-2, 4EAF40/4ED290 +2.
  - Left in 4EAF40 (125) / 4ED290 (123): register allocation (eax/ecx/edx swapped) in the inlined
    VertProjector Bottom/Top sums and around the out-of-line 4EB940 call (`add` vs `lea` for the z sum,
    `imul %esi` vs `imull mem` after it), plus a gradient compare hoisted one line early. Operand swaps
    of the z sum, the x sum, the `* kTileTexSize` product and `this->` did nothing. Also tried and ruled
    out for the 2-line WIPs: call-site sum operand orders (all 16 combos for 4EEAF0), `Fix16` locals for
    the args, u/v statement order, double/int/paren/cast u,v constants, and `f32` u locals (+6).

## Near-miss pass, 9.6f compare and exhaustive permuter (Oct 4)

Matched here: `StabilizeVelocityAtSpeed_562910`, `OnModifiedMapDataLoaded_4E8C00`,
`UpdateCarRadioAudio_57E220`, `HandlePedVoiceEvent_423080`, `GetDoorWorldPos_43B420`,
`DebugDrawProfiling_4FF250`, `do_process_loaded_zone_data_4E8E30`, `MakeTrafficForCurrCamera_5832C0` (see matching_quirks.md and the commit messages). Random-mode
permuter runs of 6 minutes (2700-4100 compiles) made no progress on 418720, 57E220, 4E6660,
516590, 427220, 56BA60, 4D6000, 414710, 4B6390 or 440D90. An exhaustive depth 1 run (every
single pass) also gave nothing on 418720. Scores are differing lines from `permuter_score.py`.

- `CarPhysics::EnforceGearSensitiveMaxSpeed_562D00` (26): with the 9.6f nested ifs in
  `Fix16_Point::ClampTowardsZero_49E480`, VC6 copies the y store and the epilogue into the first
  branch. `(y >= 0 && y > lim.y) || (y < 0 && y < lim.y)` gives 14, but it re-tests `y < 0`, so
  it was not kept. A ternary gives 20 (`setg`/`setl`). A per-component helper goes out of line
  (inline budget), and `__forceinline` brings it back at 26.
- `CarPhysics::CalculateRearWheelForce_5620D0` (10): in `v25.x *= stability`, x is already in
  ecx. The original does `mov %ecx,%eax; imull (%edi)`. Every spelling stays at 10: both operand
  orders, product temp, reference/pointer locals, `MultiplyAssign_562430`.
- `CarPhysics::ShowPhysicsDebug_559430` (8): only the scheduling of `lea 0x818` (this for
  field_650). No change from a `pFront` local or a `const Ang16&` param on ThetaText_49E240.
- `CarPhysics::ProcessPedImpact_560B40` (16): EH state around the `Negate_40ACB0` temporary
  before `Divide_442CB0`. A visible inline body called out of line keeps the state. 9.6f
  0x40F640 is Fix16_Point negate and 0x4202E0 Fix16_Point divide by Fix16; inlines_96f maps
  0x40F640 to 0x43D5D0, which is wrong (that is ApplyImpactDamage).
- `Map_0x370::AdvanceAlongRailway_4E6660` (4): `mov %edi,%ebx` (pPrev) before the `SnapZToRailway_4E65A0(x,y,&z,1,1)` call.
  Written after the call, VC6 pushes ebx (constant 1) for the two 1s (48). The a5/a6 types
  (s32/u8/bool/u32) and a block-local pOld don't change it.

- `Map_0x370::RectHitsDiagonalWall_4E11E0` (22): `return 1` gets its own EH epilogue copy. A
  `goto` to a single `return result` gets one too.
- `Map_0x370::ClassifyArrowOnSlope_4E6190` (60): the original cross-jumps case 3/4's inner switch tails into
  case 1/2; ours does the reverse. Inner case order has no effect, and outer orders only move
  the layout (4321: 76, 3412: 68, 2143: 62).
- `ProjectVert_4EB940` (22): `Camera::field_70/74` as u32 had no effect. In the original it is a
  `__thiscall` member of `MapRenderer` (`DrawRightSide`/`draw_bottom` call it with `ecx = this`).
- `sound_obj::ProcessType7_Weapon_42A500` (32): the add order of `rate + rate_adjust + random`.
  No change from regrouping, `+=`, u32/s16 types, a random local, or a dead store (the trick
  that matched 423080).
- `sound_obj::HandleCarTireScrubSound_418720` (4): the original sign-extends the divisor first,
  then reads the dividend through the call's returned pointer. A const ref plus an `__int64`
  divisor first gets the order right but reads from the stack slot (8).
- `sound_obj::ProcessPoliceRadioWordsPlayback_427220` (4): `cmp $0xF,%al` lands after the
  volatile load whatever the local's type or placement. Non-volatile locals lose the store (40).
- `sound_obj::HandleTrainStationSound_414710` (6): storing in both branches fixes the epilogue jumps, but VC6
  merges the stores and drops the else's `field_13C = 0` (10).
- `Weapon::fire_truck_gun_5E0E70` (10): one register left, the sprite pointer in eax (ours ecx).

## Near-miss pass (Oct 5)

Matched this round: see `git log` and matching_quirks.md. Scores are differing lines from
`permuter_score.py` / `quick_score.sh`; "permuter N" means N random-mode iterations that found
nothing.

Shared epilogue (the original jumps to one pure epilogue, VC6 copies it; see the tail duplication
entry in matching_quirks.md, it can't be fixed by restructuring):
- `ApplyImpactForcesAndDamage_55FA60` (32): three per-path return stores into one epilogue. One `return`
  gives the same; an initialised `Fix16 ImpulseIntensity = ...` gives the three stores but copies the EH
  epilogue into each (60).
- `HandleTrainStationSound_414710` (6): early returns, an inverted if, an explicit else `return` don't move the failure
  jumps; storing the field in both branches gets the jump targets but VC6 hoists both stores above the `cmp`.
- `RectHitsDiagonalWall_4E11E0` (22): only `return 1` into the shared EH epilogue; goto, result variable
  and a bool flag all duplicate it. `SpriteHitsDiagonalWall_4E1520` (64): the same, plus the original calls
  the out-of-line `Fix16(u32)` (0x4926F0) for the x/y block centres where ours inlines; z is an implicit
  `s32 -> Fix16` built in the argument slot.
- `ComputeScanlineIntersectionY_4F76A0`/`X_4F77D0` (52): `mov $1,%al; jmp` to the shared epilogue.
- `PointInsideRotatedBounds_5A1490` (60), `TickObject_5283C0` (282), `HandleCarImpact_5538A0` (446, also
  `pCar` in `ebx`): the same per check.
- `Char::HandleObjectCollision_548840` (36): success path into the shared EH epilogue, plus EH state; three
  dummy locals fix the state (34).
- `Explosion::EmitFireTrail_5_541430` (20): tried `if (!pNew) return`, inverted cooldown, explicit return, permuter.
- `Ped::SetObjective2_463830` (166): the `ChangePedStatesByMode` call + epilogue copied into every case;
  `/Os /O1 /Ob0` don't help.
- `Ped::ComputeAimAngle_45C9D0` (12): return tail copied into the atan2 branch; a `Fix16_Point_POD` local and
  `atan2_40F790` give 16.
- `EnforceGearSensitiveMaxSpeed_562D00` (26): y clamp store duplicated; ternary or early return in
  `ClampTowardsZero_49E480` don't help.
- `Char::CanStepForward_54FEC0` (28): the reverse: the original's first `return false` keeps its own
  epilogue (global store after the pops), ours shares.
- `Crane::PickUpCar_47F930` (90): EH epilogue copied after tail calls.

Tail merging and block layout:
- `Ped::FindUsableCarDoor_467090` (72): a `for` driver loop fixes the shape; VC6 merges the post-loop
  `return 0` into the shared fail block, the original keeps a copy with `found` after it.
- `Frontend::DrawBackground_4B6E10` (72): the two final retry blits share one tail in ours.
- `Frontend::DrawCredits_4B7AE0` (20): case 0 should jump into case 1's tail; VC6 copies the shared stores
  whatever the shape. Permuter 300.
- `AmbulanceTask::UpdateState_4FB330` (2): all 24 case orders and a no-default switch + tail give the same
  `jle` target (the original's goes to default's earlier pop/ret copy).
- `ExplosionPool::FreeLowestPriority_543690` (12): `edx`/`eax` temp swapped in two return tails; `for (u8 i)` the same; permuter 400.
- `PathFinder::FindNearbyTileMatchingSlopeType_5552B0` (54): the `return 0` epilogue sits after the loop's
  bottom test, before the out-of-line `return 1` block.
- `Ped::AttackTargetStateMachine_46D460` (46): placement of the shared `b11 = false` block.
- `Ped::MeleeAttackStateMachine_46B670` (440): the second `health >= 20` section's mugger block is merged
  into the canonical one in ours, the original keeps it inline.
- `Object::HandleSpriteZCollision_5238B0` (146): the `field_50 == 1` branch (the original's
  `mov %al,(%ecx)` reuses the compared value) and else-path block order.
- `SpriteShape::UpdateRotatedBoundingBox_5A3550` (55): one instruction scheduled differently in the 90/270
  branches, so no cross-jump.
- `CarAI::FollowRoadDirection_44A1F0` (525 -> 140): which merged `SetGoStraight` copy VC6 keeps (the original keeps the
  second), one add operand load order.
- `Ped::TaxiCustomer_AI_460820` (86): `eax`/`ecx` swaps in Fix16 compares (the original has the left side in
  `ecx`, the constant in `eax`; maybe the header's compare operators), else block placement.
  `Max(dx, dy) > kFpTwo` gives `jg`.
- `TagGameHudUpdate_4DADA0`, `PublicTransport` 57A7A0 and 572920: see their entries.
- `ManageTrafficCarDirection_448CE0` (2005 -> 1897, second switch in the 9.6f layout): nested temps packed
  in the original, separate 4-byte slots in ours; the turn-exit tails merge the other way.
- `CarAI::DetectCarAhead_44D1D0` (150): identical case tails merge into east in ours, north in the original.

Registers only:
- `sound_obj::HandleCarDoorSounds_4182E0` (286): the original keeps 0 in `ebx` and `a2` on the stack.
- `Ped::CallPoliceCar_469FE0` (102): the original has 0 in `ebx`, 10 in `ebp`; ours no zero register. Permuter 300.
- `Ped::BusCustomer_AI_461290` (12): `field_150` in `edx`, door byte `al`/`edx`.
- `Ped::IsPedAThreat_465D00` (142): register choice in the two `player_idx` blocks.
  `Ped::HandlePedHitByObject_45D000` inlines it, so it needs 465D00 first.
- `Ped::FindBestTargetPed_466BF0` (224): `pClosest` in `ebp` and `bestPed` at 0x34 in the original, ours
  the reverse.
- `Ped::Reset_45AFC0` (96): now returns `void`; bitfield clears rotate registers.
- `Ped::GotoAreaByAnyMeans_469060` (22): `cmp %bl,%al` on the `FindNearbyTileMatchingSlopeType` result,
  ours `test`.
- `Ped::Deallocate_45EB60` (16): the bit 0 clear should be a dword load to `eax`, the timer store, then
  `and $0xFE,%al`. The permuter's 12 needs a bogus `(u16)` cast.
- `CarAI::CheckRoadAhead_448770` (38): the original zeroes `ebx` right after the third `get_block`
  (`xor ebx,ebx; cmp ebx,edi`), ours `test edi,edi` and zeroes at the join.
- `Char::UpdateImmobilized_5520A0` (32 -> 12): two rotations (`ped->184` in `eax` vs `edx` before `set_xyz`; the
  rot load registers).
- `Weapon::tank_main_gun_5E10E0` (34), `army_gun_jeep_5E13E0` (30): opening register choice (angle in
  `cx`, length in `eax` in the original). Permuter 300-400.
- `Player::AddCarToHistory_5645B0` (32 -> 16): the shift loop matches; only `esi` (base) / `edi` (iterator)
  swapped. Permuter 300.
- `TrafficLight::Init_5C1D00` (742): control flow matches, no 9.6f; the original has x in `ebx`, y in
  `edi` from the prologue, frame 4 bytes bigger.
- `PoliceCrew::State6_ShutDown_574720` (46): only the entry store of the loop index; a top-level
  declaration gives the `ebp` zero register (128).
- `Hud_PlayerNames::DrawPlayerNames_5CFE40` (182 -> 180, `(u8)` cast on `IsCoordsPosVisible_435A70`): the
  original keeps `pIter` in `ebx`, `pCam` in `edi`, adds 320 early; a static inline `WorldToScreen_40CFC0`
  is worse (318).
- `DrawPlayerStatsHelper_5D61A0` (26): a local for the 18/22 offset fixes the tail but swaps `ebx`/`ebp` at
  the top (30-32); if/else keeps the registers but branches.
- `Hud_Brief::ClearAllBriefsWithPriority_5D4890` (10): `ebp` pushed only after the null check; permuter 500.
- `PathFinder::AddGridCell_554710` (42): the original uses `dx` first and pushes `ebp` only
  inside the branch.
- `Frontend::GetNextUnlockedMainStage_4B7270` (24): ours does `mov dl,al` before the `== 2` test, the
  original only on the return path. Permuter 400.
- `Object::HandleCollision_522E10` (41): a ternary for the As2C check gives the same.
- `Particle_4C::PoolUpdate_53D260` (112): the original keeps 1 in `bl` for `timer = 1` and `return 1`.
- `Char::UpdateWalking_54DDF0` (428): an explicit `test %bl` after `and $3` on the non-null `pAhead` path; the
  map pointer goes to `edx` after z.
- `InputDevices::read_input_device_498DA0` (201): the original reuses one flag for the first pass and
  `handled`.
- `gtx_0x106C::BuildCarInfoContainer_5AA9A0` (16): the original keeps `num_remaps + 0xE` in `edi` (shared
  with the cached `this`); every door CSE form moves `this` to `ebp` (76-84). The permuter segfaults on it.
- `Char::HandleGenericCollision_54A530` (514 -> 403, one `DoJump` call with a ternary condition): the
  original keeps the scaled index in `edi` across `__allshr` and the velocity pointer in `ebx`.
- `MenuItem::SelectPrevHorizontalIdx_4B6390` (4): the original reloads `field_6E` in the loop
  compare, VC6 CSEs it.

Frame and stack slots:
- `Fix16_Point::NormalizeSafe_442AD0` (52): frame 0x28 vs 0x20, nothing else.
- `CarAI::ScanAheadForObstacles_452060` (268 -> 34, new `kAng32_677A3A`, `gSin_table_667A80` indexed directly, `u8 field_2C`):
  `zpos_`/`v85` at +0/+8 vs the original's +8/+0xC, plus the `u8` temp of the third inlined
  `IsBlockRoadType`. `kAng32_677A3A`'s initial value is a guess (TODO, read it from the exe).
- `CarAI::BrakeForBlockedRoadAhead_4482C0` (225): the top `v33 = 0` goes into `v32`'s slot in the original, ours swapped.
- `CarAI::AlignToLaneCenter_44AF00` (609): each angle temp has its own 2-byte packed slot in a 0x1C frame.
- `ParticleManager::EmitBloodBurst_53E450` (291): multiply temps in other slots (frame 4 short); ours keeps 0 in
  `ebx`, the original uses immediates.
- `Particle_4C::UpdateFloatingParticle_538060` (367): the original keeps a dead store `rng_1 = zpos`.
- `CarPhysics::ComputePointVelocity_561380` (110): only slots (cos in the `point` param slot, `local_pos`
  below `old_pos`): the three points' slot order is exactly reversed; declaration order and renames don't move it.
- `Ped::CalcApproachPointNearTargetPed_4645B0` (847 -> 395): sine/cos temp at 0xC and the case 2 `Ang16` at 2 in the original, ours 0
  and 0xC; the top `angle = k180 + rot` goes through a temp in ours.
- `Explosion::EmitBuildingDebris_22_23_24_25_542E30` (533 -> 252): the sin/cos temp sits after the case locals and is shared
  by cases 0-2; case 3's value temps have their own slots.
- `Explosion::ApplyBlastDamage_541850` (264 -> 194): two slots (0x24, 0x40) shared across branches, and a
  `setle` in the `timer == 99` compare.
- `Char::GetNextRotationToward_550F60` (452): the original's `v12` is in the temps area at 0xE, frame 0x24
  vs 0x28.
- `Char::ContinueMovementAfterCollision_54B8F0` (392): the original saves `ebx`/`ebp`/`edi` after the
  `Jumping_15` early return.
- `Frontend::ChangeMenuPage_4B3170` (447 -> 354, gotos removed): three local pairs swapped and loop registers.
- `Car::HandleCarHitByObject_43F130`: frame 0x110 vs 0x118 (without `WIP_IMPLEMENTED`).
- `Camera::ApplyCarVelocityCameraOffset_436200` (156 -> 58, block-scoped atan2 copy): only the original's
  dead store of `offset.x` to 0x30 (frame 0x28 vs 0x20).
- `PathFinder::ComputePath_554AB0` (55 -> 12): the lazy `cur_z` store at LABEL_52 (a `new_z` split gives the
  shape but the wrong register, 82); the else branch's store order (reading `field_4` late gives an
  `eax`/`edx` swap, 82; the original's else-branch order gives the instruction order but `new_z` in `al`,
  not `dl`, 78).
- `Hud_Arrow::UpdateScreenPos_5D0850` (86, Oct 6): its 9.6f copy is the unpaired 0x4C7FC0 (between the
  counterparts of 0x5D0620 and 0x5D0C90). It calls exactly the helpers our source uses (vec_len, get_camera,
  sine/cosine, ProjectWorldToScreen_Hud 0x4B90E0), in the same order, so it does not show where the 66..103
  missing caller-size units are. The plain `GetLength_41E260` gives the original's out-of-line Abs/Multiply/
  Add/SquareRoot but then the projection's operators stay inline (195): 9.6f 302 -> 212.
- `Hud_Arrow::UpdateScreenPos_5D0850`: a static inline `GetLength` with a return per branch puts the
  results in one slot but pushes the `Fix16_Point_POD` ctor, one `+` and one `/` out of line (189 vs 304).
- `DrawTexture_5D8470` (76 -> 68): `rotation.rValue` brings the point ctor inline but the last `+` goes out of
  line (197).

Evaluation order and scheduling:
- `CarManager::SpawnCabAndTrailer_446530` (180 -> 162): the x/y loads of the first spawn are inside each branch
  in the original; references for the inline params are worse (338).
- `sound_obj::AdjustPlaybackRate_41A580` (54 -> 36): registers in the last
  `Fix16(snd_rate) * (speed / (v5 + speed))`; `Fix16::Abs` fixes the abs but moves the `ebx` push (58).
  Permuter 900. The original multiplies with the difference in `eax`; every form gives `imul %esi`.
- `sound_obj::Type_10_HandleCarSkidSound_418940` (108): `&gCarInfo->field_28` cached across a call in ours,
  reloaded in the original; `>= 1` on `field_AC` fixes the `pPhysics` register but gives `cmpb`.
- `sound_obj::HandleCarTireScrubSound_418720` (4): the deferred `(%ecx)` deref of the
  `GetCarLinearSpeed` result. `operator/` on the temporary computes the `field_28` address before the call
  (120); a `Fix16&` to the result gives 8.
- `sound_obj::ProcessType7_Weapon_42A500` (32): the original loads `field_14` for `GetLoopStart` before the
  rate store; all orders and permuter 400 failed.
- `sound_obj::ProcessActiveQueues_41AB80` (131): the 3D sample-manager calls load `ecx` before the
  argument registers, the 2D ones after.
- `CarPhysics::UpdateSteeringAngle_562560` (44): VC6 moves single-use division temps into their use and
  hoists the `Ratio()` call above the inlined `__allshl`/`__alldiv`; no form keeps the division first.
- `ComputeCarMassAndInertia_454410` (30 -> 22): a const-ref `inertiaBase` gives the slots; the `__allmul`
  operands stay swapped whatever the source order.
- `Char::UpdateAnimState_546360` (84 -> 80): `field_40 + kAng180` loads the constant first; a `(u8)` timer
  compare reorders but the registers are wrong.
- `Camera::IsSpriteInView_435630` (233 -> 160): the original computes the numerator first and spills
  the denominator.
- `ParticleManager::EmitElectricArcParticle_540320`, `Particle_4C` 53B670: see their entries.
- `DrawText_5D8A10` (229 -> 20, u/v were swapped): the zero u/v stores come before the `DrawQuad` pushes in
  ours, after them in the original (420 orders tried).
- `RollingDigitCounter::DrawDigitsRightAligned_492260` (286): the original keeps `idx` in a stack slot cached in `ebx`,
  `curr_char` spilled to 0x12, and `height = (c == '0' && idx != 8) ? field_13[idx] : w`. Permuter best 199,
  unnatural. Try the `DrawDigitsLeftAligned_492430` tricks (matching_quirks.md, dead parameter slots).
- `CarPhysics::UpdateZPhysics_55AD90` (84, `lea` vs `add` on `cp3 + k`), `ComputeCollisionImpulse_55F3B0`
  (68), `ProcessGroundCollisionAndSurfaceType_55B970` (244, epilogue duplication): no progress. 55F3B0's
  original constructs no `Fix16_Point` up front and sets the EH state with `movl`; ours has two ctors and `movb`.
- `MapRenderer` diagonals (`Draw*Sided*`): a u32/f32 inline getter for `field_70/74` and moving the uv
  stores before or after the project calls: no change or worse. 4ECE40, 4ECAF0, 4EC7A0, 4EC450 and
  `draw_lid`/`draw_left`/`right`/`top`/`bottom`: only the x87 scheduling blocker is left.

## Map_0x370::IsMoveOntoSlopeTileBlocked_4E0130 (WIP)

Rewritten from the original asm: ratio 0.029 -> 0.509 (permuter score 1606 -> 528). The case layout
matches now. One `switch (path_direction)`; `break` means blocked and lands on a shared
`return true` after the switch (a `return true` in a then-block gets its own epilogue copy; one
reached by a jump is shared, like the original's `je 992`). Up/down dispatch with
`if (dir != NORTH) {...} else`, right/left with a `switch (dir)` (cases EAST/WEST, then NORTH/SOUTH,
default). `pSlope`/`pBaseSlope` start at 0 (the original's two zeroed slots). The below-block test is
`dir > NO_GRADIENT_SLOPE_0` (`test; jbe`), not `>= NORTH_1`. 9.6f 0x4656D0 is the same function with
no extra helper.

Left:
- y/z registers swapped (original: z in ebp, y in edi). Moving single uses between x, y and z flips
  the allocation with no obvious rule.
- After the first GetEffectiveBlock call the original uses the block from eax; ours reloads it.
- Up case: the below-block check should jump into the down case's identical code (`jmp 47B`).
- Right case, east climb wall check: should jump to the shared `return true`; ours gets an
  epilogue (no `break` possible inside the inner switch).
- Round 8 (528, unchanged): the up and down below-block sources are identical and in ours VC6 already
  shares their `pBaseSlope` check block, but not the run from `mov %cl,%al` to the `0xFF` epilogue that the
  original's up case reaches with `jmp 47B`. `z >= 1`, declaration order and an assignment in the `if`
  don't move the y/z registers.

Renames: `field_36E` -> `field_36E_bBlockedByTerrain` (no usable ground ahead, as opposed to a wall),
`field_36F` -> `field_36F_bLowerBlockHasArrows`, params `bByRefUnk` -> `pSlopeZDelta` (1 stepping up,
0xFF stepping down onto a slope) and `bNotifyByRefRet` -> `bReportStepUp`.

### Near-miss pass, round 5 (Ped / Char / PathFinder)

- Matched: `Ped::Deallocate_45EB60` (4 -> 0): the bit 0 clear goes through a file-local
  `CompilerBitField32 ClearBit0_45EB60(CompilerBitField32 bf)` that takes and returns the flags word by
  value (`field_21C_bf = ClearBit0_45EB60(field_21C_bf);`). The by-reference helper, a direct
  `b0 = 0`, `&= ~1` masks and a local copy all keep `and $-2,%edx`; the by-value one loads into `eax`
  before the timer store and gives the original's `and $0xFE,%al`.
- `Char::UpdateImmobilized_5520A0` (6, unchanged score, real call fix): the two `-kFpOne64th_6FD868` arguments to
  `NewMovingObj_52A240` are `kFpOne64th_6FD868.Negate_4086A0()` in the original (out-of-line call; the
  scorer masked the COMDAT `??GFix16` copy). The `-kFpOneSixteenth_6FD87C` jitter stays inline (`neg`). Tried for
  the `ped->184` register rotation: a `Sprite*` local for `field_4` (16-27), no `field_184_pObj2C`
  reassignment (27), `field_40_rotation` set directly / via `Ang16 rot; rot = ...` (17): all worse.
- `PathFinder::ComputePath_554AB0` (7 -> 4): else branch `t = ypos; dir = idx2; new_z = xpos;
  idx2 = t; idx1 = 0; xpos = zpos;`. Left: the `ypos` load is the first instruction of both branches so
  VC6 hoists it above the `jge`; every order that loads `idx2` first (like the original) flips
  `new_z`/the switch register to `al`/`edx` (32-34). Temp type (u8/char), declaration position, block
  scope: no effect.
- `PathFinder::AddGridCell_554710` (19): distance written as y-part first, `* v12` last,
  s16/u16/s32 dx/dy temps (37-55), inline `DistSq`/`Sq` helpers with s16/u16/s32/u8 params (37-93): no
  gain. The late `push ebp` stays.
- `PathFinder::FindNearbyTileMatchingSlopeType_5552B0` (15): not a logic bug (the in-loop empty list
  returns 0 like the original; ours just places that block last). `for(;;)` after an entry test (23),
  explicit `return 0`, inverted `++j > 6 && !maybe_timer` early return, `if (!field_18) return 1`
  first: all 15.
- `Ped::GotoAreaByAnyMeans_469060` (12): the original compares the `FindNearbyTileMatchingSlopeType`
  result with `cmp %bl,%al` (zero register) at both sites while the `CanAllocateOfType` result next to
  it is `test`. Return type u8/char_type (header), `(u8)` cast, `!= 0`, `!= false`, `== true`,
  assigning into a new u8/bool local (inline, `&&` statement, ternary 67): no change. The 4
  `FromInt_45C4E0` calls the callee checker reports are the COMDAT `??0Fix16@@QAE@E@Z`.
- `Ped::ComputeAimAngle_45C9D0` (4): the original stores `field_130` in each branch (`cx`/`dx`) and
  re-reads it at the join, but per-branch stores make VC6 copy the return tail into the atan2 branch
  (5); `Ang16&` to the field (5), ternary (15), inverted if (26), return through a local (5-9).
- `Ped::BusCustomer_AI_461290` (6): `IsDespawning_4215B0()` at any of the three despawn checks, door
  passed directly / as `field_24C`, door local type and position: no change.
- `Ped::AttackTargetStateMachine_46D460` (18): `== 15` first at the first jumping test gives 16 but
  moves the wrong block; at the second test 104.
- `Char::CanStepForward_54FEC0` (tu.sh 2): the global store after the epilogue pops in the original;
  an inline `SetPathDir` returning false, `result = false`, dropping the `else`: no change.
## Near-miss pass, round 5 (Oct 5)

No new matches. Scores below are `permuter_score.py` lines.
- `sound_obj::HandleCarTireScrubSound_418720`: no 9.6f partner. Tried a static inline helper taking
  the speed by reference (28: the inline budget pushes `operator*` out of line) or by value (14),
  `/=` on the returned temporary (47: `lea field_28` before the call), an explicit
  `((__int64)call().mValue << 14) / max` (14: the dividend is loaded first), `Fix16 speed(call().mValue, 0)`
  (unchanged), a wrapper returning the call by value (= the `Fix16 speed = call()` form, stack slot read),
  a user copy constructor in fix16.hpp (19, RVO into the slot), and a const by-value member divide (49: argument
  evaluated before the call). The original reads the dividend late through the returned pointer, which only a
  temporary gives, but every temporary form evaluates the divisor's operands too early.
- `sound_obj::ProcessPoliceRadioWordsPlayback_427220`: the dead store has to be `volatile`. A local array,
  a `Fix16` local, `(void)&old`, `s32* pOld = &old`, a do-nothing inline taking `s32&`/`s32*`: the store is
  dropped (13). A `volatile` pointer to it gives 32. The load in both branches of the clamp gives 23/26, a comma in the
  condition 2, a precomputed `cur >= 15` bool 4, `> 14` 3, a `*(volatile s32*)&old =` store 2. The 9.6f build (0x41C000) has no dead load.
- `sound_obj::HandleTrainStationSound_414710` (6): `&&` for the two checks, early returns for each check, `if (!pDriver)
  return;`, `return` in the else, the else storing `pTrainStation` (null) instead of 0: all 6. Storing in the if
  branch only: 10.
- `CarPhysics::ShowPhysicsDebug_559430` (4): `ThetaText_49E240` as an `Ang16` member (9.6f 0x49E240
  is `__thiscall` on the Ang16): no change.
- `CarPhysics::CalculateRearWheelForce_5620D0` (10): `MultiplyByFix16_inline_5620D0` returning
  `Fix16_Point&` (as 9.6f 0x49E3A0 does), explicit `__int64` products in both orders, `x = x * f`, a
  `const Fix16*` parameter, a file-local helper (16: budget): all unchanged. The original multiplies `imull (%edi)` (the
  factor through its reference pointer); ours loads the factor into eax from the cached `gCarInfo` base.
- `CarPhysics::ProcessPedImpact_560B40` (16): declaring `Divide_442CB0` `throw()` drops the EH state
  stores around it (16 -> 14), but breaks `Object::ResolveCollisionWithPed_5229B0` (MATCH, same
  `Negate_40ACB0().Divide_442CB0()` pattern with the state stores), so it was not kept. The rest is temp slot placement:
  ours puts the `ComputeRelativePointVelocity_561130` return temporary in v16's slot (0x20, so v16.y's store is
  dropped), the original at 0x18. Declaration order of the 4 points and v16 makes no difference. v16 as a `Fix16_Point` in place of
  `unused` gives 126; an early `v16.x` store changes nothing (16).
### Near-miss pass, round 5 batch (2026-10-05), no new matches

- `InputDevices::SetAltKeyState_498CB0` (1): still a byte load. Also tried `(u8)(u16)a1`, `(u8)(s16)a1`,
  `(s32)(u8)a1`, `(u8)(a1 & 0xFFFF)`, store then `>>=` on the global, `u8 v; v = a1; v >>= 7`, static inline
  helpers taking `const u8&`, `u32`, `s32`, ternaries `((u8)a1 & 0x80) ? 1 : 0`, and `u16`/`s16` parameters
  (header). `(a1 & 0x80) >> 7` and `(a1 & 0x80) ? 1 : 0` give `shr eax` + `and $1,%al`.
- `KeyboardLayout::GetLayout_4D6000` (3): `char Buffer[4] = "  "` (21, copies 3 bytes), sscanf in a static
  inline `HexToInt` returning the value, a `char*` walking pwszKLID+6, an `s32* pV = &v2` argument: all 3.
- `PlyDat::SavePlySlotDat_56BA60` (2): all locals up top, `len = 126` just before the call (4),
  outer `do/while(--k)` count-down (18), `size_t len = 126` initialiser: no change.
- `TagGame::SetNewFugitive_516590` (2): a static inline `SetArrowColour(Hud_Arrow*, Player*)`
  holding the null check (2), if/else inverted with the message first (24), `Ped* pPed` local / no local /
  `Player*&` / `this->` + pPed (all 5: reload goes to `ecx` and the else's gHud moves to `edx`).
- `ExplosionPool::FreeLowestPriority_543690` (6): `pObj->field_1A_timer = 0` in the in-loop return (14), `field_0[next_idx]`
  there (38).
- `Player::AddCarToHistory_5645B0` (8): indexing `field_54_car_history[i]` instead of the iterator (21).
- `DoorData::Init_49C340` (8): a `gmp_block_info* pBlock = &blockData` for the case stores (8, VC6 still
  hoists the tile load above the v8 store).
- `PedGroup::DestroyGroupArray_4C8E60` (6): it is the `_$E` atexit destructor of `pedGroups_67EF20`; not attempted.
- `InputRecorder_67F8B0::modify_inputs_4CDF30` (8): the toggle as a static inline `ToggleBits(s32&, s32)` (12).
- `TrafficSpawner::SpawnTrafficCar_582480` (11): both case 1 and case 2 written `if (!field_8) {x_step = 1 ...} else
  {... x_step = -1}`: with identical statement order VC6 merges the whole case tails (23); with case 1's then
  block as `x_step = 1; xpos = ...` (or case 2's) the else blocks merge but the surviving `-1` block is
  case 2's, laid out after case 2 (11, same as now); case 1 normal + case 2 inverted (12). The original keeps
  case 1's copy. VC6 keeps the later copy in every form tried (also true for case 4 -> case 3).
- `Frontend::GetNextUnlockedMainStage_4B7270` (7): 9.6f (0x453230) has the same shape as 10.5. Writing the
  param in place with an `old_idx` copy (21, new slot), `result = main_stage_idx` only on the `== 2` path
  (20: VC6 propagates the constant 2), `return main_stage_idx` there (20, branchless), testing `result == 2`
  (7).
- `gtx_0x106C::BuildCarInfoContainer_5AA9A0` (6): `u32 doors_off = num_remaps + 0xE` indexing
  `((u8*)p)[doors_off]` twice gives the door code but moves `this` to `ebp` (26), as noted before.
- `MenuItem::SelectPrevHorizontalIdx_4B6390` (1): the matched sibling's `u16& selected_idx` (+ `BYTE
  tmp` flag) trick does not carry over (10): here `field_7E` is not hoisted, so `ebp` is free and VC6 copies
  `si` into `di` instead of reloading. `*(u16*)((u8*)this + 0x6E)` still CSEs (1), `*(volatile u16*)&` (22).

## Round 6: "missing callee" audit (callee multisets via COFF relocations)
- Only `TrafficLight::Init_5C1D00` called different functions. In 10.5 the pavement checks also go
  through `GetBlockOrNull_452980` (new inline `Map_0x370::IsBlockPavementTypeAt_452980`), and the four lights
  call the out-of-line `LightPool::Alloc_5C2B70` and `sub_5C5CD0` (= out-of-line
  `LightIntensityRadius::SetRadius_463F10`, now `SetRadius_5C5CD0`, WIP, our body is 26 bytes like the
  original). New inline `LightPool::InitOutOfLine_469010`. Callee multiset now equal, 742 -> 738.
- No missing logic in the others: their source already has every call, VC6 tail-merges identical call tails
  that the original keeps apart (`MeleeAttackStateMachine_46B670` AddCash 1 vs 2, `HandleCarImpact_5538A0`
  Kill 5 vs 6 / ChangeNextPedState2 3 vs 5, `HandleImpact_528E50` PoolGive 2 vs 3,
  `ContinueMovementAfterCollision_54B8F0` set_xyz_lazy_451950 1 vs 2 / DispatchCollision 7 vs 8,
  `FindBestTargetPed_466BF0` IsSpriteInView 1 vs 2), or the other way (`CarThreadTriggers::CheckThreadTrigger_5C8780`: the original
  merges case 8 into case 6's GetPedVelocity_45C920 call, ours keeps 2). Tried without effect: 5538A0 branch 3
  with the state/blood-burst tail copied into each arm (482), 528E50 `if (done) { PoolGive; break; } return;`
  (61), 466BF0 `bInView` local set in both arms (224).

### Round 6 (9.6f-at-0 WIPs, tail/epilogue leftovers)
All counts are `tu.sh` diff lines (stack offsets ignored).
- `HandleObjectCollision_548840` (9): three extra `Fix16_Point` locals at the top give the original EH state 4
  (8 lines), the "v19 = 4" in the old Hex-Rays comment agrees. Left: the success path `jmp`s to the shared EH
  epilogue. `goto END`, if/else around `field_5C = 10`, `point` declared in the block (18, copy elided) don't help.
- `HandleCollision_522E10` (16): AsObject2C_40FEC0 as a result local or a ternary, and passing `As2C()` straight as
  the argument (9.6f pushes `&v13` first) change nothing. The matched `DispatchCollision_55CA70` has the same
  As2C shape and there VC6 copies the call into both arms, as ours does here.
- `PickUpCar_47F930` (16): only the two `call; jmp shared-EH-epilogue` exits differ (same class as 548840).
- `DoorData::Init_49C340` (8): a `gmp_block_info*` alias, an inline member setter for the pair, `u16` tile
  idx field, `v8` as s16/s32/u32 (10) don't stop VC6 hoisting the tile-idx load above the v8 store.
- `ClearAllBriefsWithPriority_5D4890` (4): 10.5 is byte-identical to 9.6f; only `push %ebp` is shrink-wrapped
  after the `pIter` test in the original. `if (p) do {} while (p)`, `break` for the inner `return`, if around
  StartCurrentBrief, local order and a `u32` param don't help; `priority == field` is worse (5).
- `EnforceGearSensitiveMaxSpeed_562D00` (8): only the y clamp store + epilogue copy (see earlier entries).
- `TryCreateRoadblockAt_577370` (12): writing the bBothSides arm as `if (r1.active) { if (!r2.active)
  r2.create(3); } else r1.create(3);` makes VC6 merge the two `r2.create(3)` calls (9 lines), but with the
  wrong block order. Early `return` after each r1 create plus one shared r2 check after the if/else also
  gives 9 (the r2 test isn't copied into the bBothSides arm). The else arm inverted the same way gives 40.

### Round 7 (structure score, control flow and call order)
Scores are `permuter_score.py --structure` (normal score in brackets).
- `ComputeScanlineIntersectionY_4F76A0` 46 -> 34 (76 -> 52): `pd = p1.Sub_40AC80(p0)` (operator- called by
  name) gives the original's EH frame for `pd`. Left: success returns `mov $1,%al; jmp` to the shared EH
  epilogue (tail duplication class). `4F77D0` scores the same both ways (34), left as is.
- `HasGreenArrowForPathDirection_4E5E90` 44 -> 40 (56 -> 58): no `default:` label, `return a3` after the switch.
  `if (a3) return X; return Y;` merges the wrong calls (40 too), `if (!a3)` 46. Original cross-jumps case 4's
  false call into case 3's true call and case 1's false call into the tail of that block.
- `ClassifyArrowOnSlope_4E6190` (48): logic checked against the asm (all four directions correct). No outer default, inner
  `switch (a5 - 2)` (82), `return 0` vs break: no change; the original jumps case 3/4 into case 2/1's dispatch.
- `SpriteHitsDiagonalWall_4E1520` (58): the original calls `Fix16::FromInt_4926F0` (out-of-line Fix16(u32))
  + `Add_408660` for the block centre. `static_cast<const Fix16&>(Fix16((u32)x))` and `SetXY_432860` for the
  points leave the ctor inline (no change).
- `DrawDigitsRightAligned_492260` (156): ternary height, `offset_byte` local as in `DrawDigitsLeftAligned_492430`, `(u8*)` reload of
  `field_13_offset[idx]`: all still thread the second `c == '0' && idx != 8` test (no change).
- `DrawBackground_4B6E10` (48): `blitRet =` on the first retry, explicit `return;`: no change.
- Control flow and calls already match, only scheduling/regalloc left: `IsSpriteInView_435630` (56; num/den
  locals no change), `SpawnCabAndTrailer_446530` (64; zero kept in a register), `DecodeReceivedPacket_51F210` (124;
  `mov $3,%ebx`, `pBytes[4]` reloaded after the `pBytes[1]` store), `ShowJunctionIds_588620` (68),
  `CallPoliceCar_469FE0` (48; original keeps 0 in `ebx` and compares call results with `cmp %eax,%ebx`).
- `SetObjective2_463830` (146), `PickUpCar_47F930` (54): tail duplication class, not retried.

### Near-miss round (Oct 6)
Scores are `sc.sh` lines. Matched: `ProcessType7_Weapon_42A500` (see matching_quirks.md, "A call result summed
in one expression"); the same form replaced the dead-store workaround in the matched `HandlePedVoiceEvent_423080`.
- `TryCreateRoadblockAt_577370` (36 -> 32): the `bRoadblock2Active` local dropped, field read in each arm. Left:
  the bBothSides arm's `r2.create(3)` should cross-jump into the else arm's copy. Tried `return` after any subset of
  the creates (32), one shared `r2.create(3)` after the if/else with early returns (50-77, VC6 copies the call back
  or merges r1's create instead), `PoliceRoadblock*` locals (32-105), a ternary orientation (106). Permuter 1200.
- `AmbulanceTask::UpdateState_4FB330` (2): `HandleObjectiveState` once after the switch with `return` in the other
  paths (18: the join goes last), `<= 500` + break/return, `++` in the condition, `return` after the state store,
  no trailing `return`, `default` with break/return: all 2. Permuter 1500.
- `TagGameHudUpdate_4DADA0` (54): the original never stores 59 to `gNetTimerBlinkCounter_6F5B74` on the first flash (jump-threaded
  into the `> 0` test with 59 in `ecx`), so the timer is likely a local (`timer = byte ? dword : 59`), but layout
  is the gap: the original puts the `if (!gNetTimerFlashing_6F59C0)` block right after the condition, then the not-flashing
  block + pager clear, then the rest. Tried: if/else with the rest after (B goes first, 56-211), a `gNetTimerFlashing_6F59C0`
  test after the if/else (threaded, 56), inline `IsTimerFlashTime` (54/142), goto (93/211). VC7 (`sc7.sh`, 9.6f has
  the same layout) puts the first-flash block after the first `||` term with the early-return form (58).
- `gtx_0x106C::BuildCarInfoContainer_5AA9A0` (8): 9.6f has `mov %edx,%eax` before the `lea 1(%eax,%eax)`, a
  conversion on the door count; static inline `DoorsLen` helpers (u8/s32/u32/u16 params and returns), `s16`/`u8`
  casts, `u16`/`s16`/`s32` `off`/length types, `remap[num_remaps]` indexing: all 8 or 76+ (`this` moves to `ebp`).
- `DrawPlayerStatsHelper_5D61A0` (10): `s32 width` puts width in `ebp`, which has no byte register, so it is loaded
  through `ecx` (32); separate assign, `-width + base`, `base -= width`, `s32 x_offset`, field read without the
  getter: 26-44. Permuter 1100 found nothing natural.
- `PoliceCrew::State6_ShutDown_574720` (46): `u8 i = 0` at the top in every spelling (`char_type`, assign,
  `i++`) gives the `ebp` zero register (128).
- `ScriptManager::LoadStringTbl_5121E0` (52): the original's `test %ecx; jbe` before the second loop is a
  rotated `while (total < tableSize)`, not `if (tableSize) do {} while`, and the empty-table store reuses eax from
  the memset; a `while` gives the shape but shifts registers (94; VC7 76). The dead `(len + 9) & ~1` in the first
  loop is also in 9.6f; an unused aligned-length local is removed (52).
- `sound_obj::ProcessOtherObjects_41F520` (30): the vol 50 else-if of case 18 jumps into case 19/20's else-if tail
  at `sample_index = 1` in the original (so its own `bLoop = 0` stays). All six orders of its first three stores:
  only the current one cross-jumps (from `bLoop`), the others don't merge at all (34-43).
- `sound_obj::ProcessPoliceRadioWordsPlayback_427220` (4): a volatile read (`*(volatile s32*)&field_552C[cur]`)
  puts the `cmp` before the load like the original but loses the stack store (24); volatile on both: 4. Uses
  folded away later (`old - old`, `old * 0`, `*p = *p`, `old != old`) lose the store (40).
- `sound_obj::HandleCarTireScrubSound_418720` (4): `Fix16& speed = call()` (8), `Fix16 speed = call() /= max` (worse).
- `sound_obj::HandleTrainStationSound_414710` (6): store only in the if branch + `= pTrainStation` in the else (10), early returns
  for the two checks (6), no `pDriver` local (22), a `pCar` local (10).
- `MenuItem::SelectPrevHorizontalIdx_4B6390` (4): `u16&`/`u16*` to the field for the loop compare (28),
  `(s16)` casts on either side (4-50), a `bool` flag (4), comparing against the field at the end (28). VC7 also CSEs.
- `KeyboardLayout::GetLayout_4D6000` (4): swapped byte stores (12), `u32 v2`, a `char*` to `pwszKLID[6]`, `u16` copy
  (26), `strncpy`/`memcpy` (26-28), an inline returning the buffer as the sscanf argument, a comma expression: 4.
- `Frontend::DrawCredits_4B7AE0` (20): a Duff-style shared tail for cases 0/1 (98), store order swap (20).

### Near-miss pass (after the Fix16_Point split)
Scores are `sc.sh` lines. No new matches.
- `PathFinder::ComputePath_554AB0` 12 -> 8: `new_z` loaded first in the `abs < 1` branch (so the two branches
  don't both start with the `ypos` load, which VC6 hoisted above the `jge`), `t = ypos` first in the else
  branch (keeps `new_z` in `dl`). Left: in both branches the original stores `field_1B` before the second
  load; every order that does that (dir first, `t` after dir, `t` in the old `field_4_zpos` char) swaps
  `al`/`dl` for `new_z` and the switch index (82). Permuter 980 iterations from 8: nothing.
- `Particle_4C::UpdateAttachedEmitter_state_9_10_53B670` 61 -> 43: `Ang16 jitter; jitter = Fix16_To_Ang16(...)`,
  then `Ang16 angle = sprite->field_0; angle += jitter;` gives the original's load/add/store. Left: that slot
  is 0x10 (original 0x12, a dead 2-byte object below it), and the `<= 40` block's `zpos +=` (VC6 schedules
  the zpos load above the flags store, so no cross-jump into the 41..59 copy). `zpos = zpos + d`, `d + zpos`,
  `mValue +=`, an address-taken zpos: no change.
- `CarAI::AlignToLaneCenter_44AF00` (9): the only call difference is the 6th `PolarToCartesian` (else switch, west_4):
  the original calls 0x408680 for its cos product, as for the first five; written as `PolarToCartesian` VC6
  inlines both products there (nested budget 142, needs < 114). `inlsim --scan` gives exactly the original's
  6 out-of-line products for caller size -415..-472, or with >= 7 extra free sites after that site. Writing
  the 13 `Ang16(a - b).Normalized_406C20()` as `Ang16` operator+/- (ctor -> Normalize two levels down) gives
  exactly the original's 13 out-of-line / 2 inline Normalizes AND the 6 products with caller size +70..+212,
  but every operator form computes the sum in 32 bits (`mov mem,%edx; sub`, original `sub mem,%dx`): (s16)
  cast, s16 local, const method, by-value param, `(s32,s32,s32)` ctor, `.Normalized_406C20()` inside the
  operator all 32-bit. Only the top-level `Ang16(int)` form is 16-bit. Getters in the set_xyz args give the
  right count but change the tail merges (294).
- `CarAI::ScanAheadForObstacles_452060` (32): `zpos_` uninitialised (258), the `v7` block removed (126), cos/sin order (210),
  `Fix16 c = cos; c.Multiply(v7)` / assigned v7 (32). Permuter 500: nothing.
- `Weapon::fire_truck_gun_5E0E70` (10): moving the function (and its globals) to the top of the TU, an
  `EXTERN` `kAng180_706DFA`, `Ang16(...).Normalized_406C20()`, `AddNormalized`, `operator+`, no turret local,
  a `Sprite*` local: all 10 or worse. Permuter 800: nothing.
- `Map_0x370::AdvanceAlongRailway_4E6660` (4): `SnapZToRailway_4E65A0` parameter types s32/char, char/s32, u8/bool, s32/s32 change
  nothing; `pPrev = pBlock` after the call caches 1 in `ebx` (48), before `dist +=` / the `get_block`/the
  `SetRoadBlockAt` (82-94).
- `Particle_4C::UpdateCircularBurst_state_5_539890` (8): cases 4/5 both `set_id; dir.x = 0; dir.y = ...`
  (73: case 5 is then exactly the original's, but case 4 is scheduled `mov $0xE,%ecx` first and not merged),
  `dir.y` before `dir.x` (69), mixed orders (73/94), case 5 before 4 (77/126).
- `Ped::ComputeAimAngle_45C9D0` (12): per-branch `field_130` stores (14, tail copied into the atan2 branch).
- `CarAI::CheckRoadAhead_448770` (38): `!(a && b ...)`, `||` of the negated tests, `pBlock_____ = 0` before the
  get_block: same IL, no change.
- `ExplosionPool::FreeLowestPriority_543690` (12): the in-loop return as `smallestVal_idx = last_idx/next_idx; break;` (88/68).
- `CarThreadTriggers::CheckThreadTrigger_5C8780` (84): `field_30_sprite_type_enum` / swapped compare in case 1 do not stop the pSprite
  load being hoisted above the jump table.
- `TrafficSpawner::SpawnTrafficCar_582480` (8): six other if/else and statement orders for cases 1/2: 142-176.
- `PedGroup::DestroyGroupArray_4C8E60`: still the `_$E` atexit thunk, not reachable from source.

### Ang16 operator pass (AlignToLaneCenter_44AF00)
- `CarAI::AlignToLaneCenter_44AF00` 9 -> 0 (MATCH): the 15 lane angles as `Ang16` operators with the angle global as
  the left operand (`kAng180_677ADE + kAng12_677A2E`; with `kAng12_677A2E` as `this` in the adds VC6 loads both
  globals as 32 bits, see matching_quirks "Inlined Ang16 operators on globals"), all eight rotations as
  `PolarToCartesian_41FC20`, and `Fix16 x_off, y_off` declared once per switch instead of per case (the
  inline budget then cuts exactly where the original does).
- Same operator rewrite (both add operand orders) on other WIPs, all worse, left as they were:
  `CarAI::FollowRoadDirection_44A1F0` 122 -> 494/707, `Char::HandleGenericCollision_54A530` 267 -> 349,
  `Char::UpdateFleeOrRunning_5504F0` 310 -> 396, `CarDoorAlignmentSolver_545AF0` 875 -> 879,
  `Map_0x370::AdvanceAlongRailwayChecked_4E7190` 218 -> 655, `ParticleManager::EmitWaterSplash_53F060` 458 -> 459;
  `Map_0x370::AdvanceAlongRailway_4E6660` 4 -> 4.

### Near-miss pass (CarPhysics open again)
Scores are `sc.sh` lines.
- `CarPhysics::UpdateSteeringAngle_562560` 44 -> 0 (**MATCH**): new inline member
  `GetScaledTurnRatio(Fix16 scale, s32 turn_direction)` called with the division as the first (by-value)
  argument, see matching_quirks "A computation ahead of a call in one expression".
- `Sprite::PointInsideRotatedBounds_5A1490` 60 -> 4: `char_type result` set on every path and returned once
  (see matching_quirks "A `char_type` result variable keeps the jumps to one shared EH epilogue"). Left: the
  `bool` conversion sits in the shared epilogue instead of on the last path. `bool`/`s32` result, early
  returns, `char_type` return type (the only caller is `SpriteHitsDiagonalWall_4E1520`), a `||` chain through
  an inline "rotate and test" helper (758): worse.
- `CarPhysics::SpawnSkidSegment_55D200` 58 -> 54: `*pBoxCorner = arg_4` (struct copy: both loads, then both
  stores) and `/ 2` instead of the `box_idx = 2` IDA artefact (the length then takes the dead `box_idx` slot as
  in the original). Left: the original also puts the `2` temporary in that slot (ours: a frame slot), and the
  clear branch falls into the shared EH epilogue while the main path jumps to it (ours copies the epilogue).
  Inverted condition, `return` after the copy, `return` in the else: same or worse (144). No `obj_x/obj_y`
  locals, declaring them after `len`: same 54; `len` assigned (136), `len` before `r` (96).
- `CarPhysics::UpdateZPhysics_55AD90` (84): `Fix16::Add_ref` for the `cp3 + k` compares: no change (the
  original computes the sum with `lea` into a third register). Permuter 800: best 66, only by using the
  `get_cp3_40F800()` getter for the first `field_6C_cp3` read (not applied).
- `ComputeCollisionImpulse_55F3B0` (68): `RelVel * -(k + offset)`, `-(offset + k)`, a `restitution` local:
  no change (the original loads RelVel into eax and the negated sum into ecx; ours `imull` from memory);
  the dot product written into the expression or assigned: 283-548 (inline budget).
- `Char::TurnToFreeAdjacentFace_54C3E0` (58): non-const / `u32` / assigned `face`, `char_type unknown`, `unknown` declared
  after `face`: 58-66. Permuter 700: nothing. The original's tail copies use different registers per copy
  (B: ecx/edx, C: eax/ecx), so only one of them cross-jumps one instruction earlier.
- `SpriteShape::UpdateRotatedBoundingBox_5A3550` (57): height declared first (302), depth first (782), declare
  then assign (57). Permuter 600: nothing.
- `Ped::CallPoliceCar_469FE0` (102): the original keeps 0 in `ebx` (9.6f and VC7 too). `u8 x = 0, y = 0, z = 0;` at the
  top (then assigned) gives the zero register and 30 lines, but adds three byte stores the original doesn't
  have; not applied. `pCar = NULL`, `!= 0`/`!= false`/`== true`/casts on the `SpawnCrewInCar_5703E0` test: no
  `cmp %bl,%al` (always `test`).
- `CarAI::ReactToNearbyCar_451980` (96): `kAng180 + field_10_angle` (global as `this` in both sums) 96,
  global on the right 106; the real gap is `v21` spilled while the original keeps it in `bp` (and spills
  `field_0_car`), which also makes `kAng180 + v21` a 32-bit add.
- `Map_0x370::SpriteHitsDiagonalWall_4E1520` (64): `Fix16((u32)x).Add_408660(half)` / `+` (66/234). The
  original calls the out-of-line Fix16(u32) copy (an argctor) and constructs the z argument in place with
  `mov %esp,..` (EH arg address), plus the shared-epilogue jump.
- `Camera::ApplyCarVelocityCameraOffset_436200` (58): rewritten in its 9.6f shape (0x41EBF0, 186 -> 8 there;
  only the bool vs s32 Ang16 compares are left): `Ang16 angle` declared first, `(> 45 && < 135) || (> 225 && < 315)`
  picks `Fix16(240)`, `*=` for the trailer and suspicion scaling, `(Fix16(8) - z) + *pZ`, `radius` assigned into a
  function-scope local. Same 58 in 10.5, without the block-scoped copy trick.
- `Camera::ApplyCarVelocityCameraOffset_436200` (58, older): `offset` declared in the block, `PolarToCartesian`
  with `offset.x/.y` as the outputs: `offset` stays in registers (62/150), the original keeps it in a frame
  slot and stores `offset.x` before the second `Multiply_408680` call.
- `PedGroup::GroupAttackPed_4C9B60` (104): `pOther = pPed->field_164_ped_group` before the test gives
  the original's `ebx` for it but loses `pPed` in `edi` (132).

### Near-miss pass (byte bit fields)
Scores are `sc.sh` lines.
- `Ped::Reset_45AFC0` 96 -> 0 (**MATCH**): `field_224` is now a union with a `CompilerBitField8`, and its
  three clears/sets are bit field stores; the `0xEF` byte clear no longer shares the `0xFFFFFFEF` mask
  register with `field_21C_bf.b4 = 0` (see matching_quirks "Bit clears on byte flag fields"). Plus
  `field_1F8_run_speed` stored before `field_1A0`, as in the asm.
- `Char::UpdateFleeOrRunning_5504F0` 310 -> 260: logic fix `field_58_flags &= 0x7F` -> `field_58_flags_bf.b7 = 0`
  (the old form cleared bits 8..31), and no `(u8)` cast in the slope bit copy, which gives back the `ebp` zero
  register. Left: the slope flag is an `int` in `ecx` in the original (an `s32` local gives that but loses
  `ebp`, 318), the frame slots of the IDA locals, and the argument load order of the first `get_block` call.
- `Start_NetworkGame_5E5A30` (170): a nested single-exit version with a `char_type result` and a
  `bConnected` flag (the `char_type` result trick of 5A1490) still copies the EH epilogue into the
  `result = 0` paths (380). The original also has an unused dword between the GUID (0x10) and the path
  buffer (0x24) in both 10.5 and 9.6f; a 20-byte GUID holder fixes the slots (170 -> 106) but is not
  natural, so not applied.
- `Sprite::Draw_59EFF0` (104): only x87 scheduling inside the four `ProjectWorldPointToScreen_4BA4D0`
  expansions (where the `(u32)` centre conversions and the vertex index load go) and a one-byte size
  difference; not retried.
- `Ped::TaxiCustomer_AI_460820` (86): `Max(dx, dy) > kFpTwo || bit || !passengers.IsEmpty() ||
  IsDespawning()` as one condition (the original's block shape) 88; `Fix16 dmax = Max(...)` (assigned or
  initialised) 86; `kFpZero != GetVelocity()` 106, `.mValue` compare / `!(==)` 88, a `vel` local 120-130.
  The original loads the compared value into `ecx` and the constant into `eax`, the opposite of
  `TrainCustomer_AI_461530` (matched, same expression).
- `Char::UpdateAnimState_546360` (80): `(u8)` on the `field_68 > 5 ? 3 : 4` ternary gives the
  original's byte compare (`jbe`) but the ternary result lands in `cl` and `field_68` in `al` (original:
  the reverse plus a `mov %cl,%al` copy before `inc`), 118; `frame_limit = ...` local, `<= 5 ? 4 : 3`,
  `4 - (f > 5)`, a `FrameDelay(u8)` inline (u8/s32/const ref), operands swapped: 118-124. VC7 (`sc7.sh`)
  shows the same swap. `kAng180 + field_40`, `Ang16(a.rValue + b.rValue, (u8)0)` either order,
  `AddNormalized`: the constant is still loaded first (80).
- `sound_obj::Type_10_HandleCarSkidSound_418940` (108): the original divides with the dividend shifted
  first and `gCarInfo_48->field_28` loaded fresh after the call; `call() / max` caches `&field_28` before
  the call (ours), and `/=`, a `speed` local, `v4 = v4 / max` or the division inside the multiply all load
  the divisor first (108-122).
- `Particle_4C::UpdateSkidOrScrapeSpark_state_40_41_53A280` (166): `++field_46_sub_state == 5` with
  `field_46_sub_state < 4` gives the original's `inc %bl` but no `mov %bl,%dl` copy (240); `u8/s8/char/s32
  sub = ++field` 240-244; `u16/s16/s32/u32 sub` 166. The original has `this` in `edi`, ours `esi`.
  Permuter 800 from 166: 96, only by inlining the state-40 multiply (`corner.x * cos`) that the original
  calls out of line.
- `Garage::ParkCarAtDoor_534700` (116): the original pushes `&field_38` before the `field_40` compare;
  reading `field_C_pCollisionShape->field_4_height` directly gives that (106), but 9.6f calls
  `IsLongerThanOneBlock_447ED0` -> `GetHeight_447E70`, so not applied (an inline copy of 447ED0 is 116).
  Permuter 1000 from 106: 73, by regrouping the `SetXY` sums (`w1 + Fix16(y) + d`,
  `kFpTwo + (Fix16(y) + w1)`) and swapping case 3's branches; noise, not applied.
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180` (121; the earlier 266 was a wrong needle): no `pChar`
  local, `Car* pCar` declared first, `gStoredCar->Reassign(8)` in the else: 121.
  `pParam2->field_8_car->Reassign(8)` gives the original's `eax` for `pCar` (107) but VC6 then folds the
  `four` local into immediates.
- `RouteFinder::ShowJunctionIds_588620` (136): the original stores the junction x/y bytes to the stack
  around the `FindGroundZ` call and converts them again after it (no CSE of `Fix16(x)`/`Fix16(y)`).
  `ProjectToScreen` taking `u8 x, u8 y` (converted inside) is worse (186).
- `NetPlay::ReceiveGameMessage_521890` (168): the original loads `timeGetTime` into `edi` and calls
  through it (three calls); ours calls the import directly each time. Not retried.

## x87 scheduler pass (Draw.cpp, sprite.cpp, ProjectVert_4EB940)

- `DrawText_5D8A10`: **MATCH** (20 -> 0). regsearch: window 38 (the glyph quad) needed 4 more nodes
  (limit 76) so that the zero u/v stores fall into the next window, after the `DrawQuad` pushes. Two
  per `Fix16 u/v(((w - 0.0001f)))` argument does it. The last `ecx`/`edx` swap in `cur_xpos + sprite_w`
  went away with `sprite_w`/`sprite_h` declared before `cur_xpos`. Parens in the `Fix16(f32)` ctor body,
  an `f32` local for the argument, `(0.0f)` zero stores, swapped sum operands or a `right` local: no
  effect or worse.
- `DrawTexture_5D8470` (78, Oct 6): its 9.6f copy is the unpaired 0x4CBDB0 (right after DrawFigure's 0x4CBA50).
  The 9.6f shape: `if (scale == one && rotation == zero) flags = 0x10000; else flags = 0;`, the half sizes assigned
  into locals, `point.SetXY_432860(+-v12, +-v13)` for the corners, `(x_pos + point.x).ToFloat()`. That scores 12
  against 9.6f (from 361; only the u/v/z store order and the `a9` load) and replaces the raw-negate inline-budget
  hack, but 10.5 goes 68 -> 78: everything left is x87/integer interleaving and regsearch's best is 17 (2 nodes
  per window), so not only the window breaks.
- `DrawTexture_5D8470` (68, older): regsearch best 19 (its metric) at limit 78 in every window, so it is not
  only the window breaks: the first `RotateByAngle` push order and vertex 1/2 load placement also
  differ. Greedy over 0-2 parens on each vertex `ToFloat()`, u/v and the `[3].z` store position: best
  21 (from 28; stack offsets ignored). The natural `[3].z` order (z right after y) scores 74.
- `Sprite::Draw_59EFF0` (104): regsearch says 15 nodes short per window (limit 65 -> 4). Greedy and
  all-pairs searches over parens in `ProjectWorldPointToScreen_4BA4D0` got to 2 lines with
  `pVert->x = ((((f60)) * (((px) - (cx)))) * (pVert->z)) + cx)` and the y line the same minus the
  `point.y` paren plus an outer one (ugly, not applied). What is left: the expansion-1 y-line `fmulp`
  at the start of a window issues before `mov %edx,0x14(%esp); mov $5,%edx` (see matching_quirks.md).
  With free double-paren/`f32`-local conversion helpers in place of `ToFloat()` the best is 10.
  `u32` temp for the screen centre (as in 4EB940): no effect.
- `ProjectVert_4EB940` (11 -> 4 with parens, not applied): regsearch limit 71 (9 nodes) gives 4;
  greedy over parens in the z/x/y lines and `set_vert_xyz_relative_to_cam_inlined` also 4 (`(1.0f / ...)`,
  `((xpos.ToFloat())) * ((f60))`, and four pairs round the y line's f60). Left: `mov %ecx,%eax` one
  slot early at the function start and `pop %ebx` before the last `fmuls`.
- `DrawFigure_5D7EC0` (430), `4EAF40`/`4ED290` (register allocation), the slopes (356-617) and
  `Draw_4F6A20` (structure): not x87 scheduling problems, not worked on.
### FPO marker follow-up (near misses)
- Matched with the FPO markers: `Char::HandleObjectCollision_548840` (three unused `Fix16_Point` locals give
  EH state 4, the shared-epilogue jump now comes for free), `CarPhysics::SpawnSkidSegment_55D200` (`Fix16 len`
  declared at the top: it and the `/ 2` temporary then share the dead `box_idx` slot), `SpriteShape::UpdateRotatedBoundingBox_5A3550`
  (left/right/top/bottom declared, then assigned through the `Fix16_Rect` getters 9.6f calls; initialised they
  interleave), `Map_0x370::SpriteHitsDiagonalWall_4E1520` (`Fix16((u32)x).Add_408660(half)` and plain `z_pos`
  for the by-value z argument), `Start_NetworkGame_5E5A30` (`char path[MAX_PATH]`, the frame was 4 bytes short).
- `TrafficSpawner::SpawnTrafficCar_582480` 161 -> 8: cases 3/4 need `ypos = ...; y_step = 1;` in the `!field_8` arm, then
  case 4 cross-jumps into case 3 again. Left: case 2's `-1` block. Of two identical tails VC6 drops the copy
  that is a whole label block (its label is retargeted); with both whole the later copy survives. The original
  keeps case 1's `-1` label block, so case 2's copy must have been the whole block while case 1's was not; no
  if/else polarity or statement order (64 x 64 combinations, all case orders) or ypos written in both arms does it.
- `sound_obj::ProcessOtherObjects_41F520` (4): `max_distance` before `calc_distance` in case 13/14 (the original
  order) keeps 4/12 and 13/14 apart as in the original, but fire then cross-jumps into 13/14 (from `xor bl`)
  instead of 4/12 (from the volume store). All 5040 orders of the 13/14 statements after `samp_idx`, and 42
  joint orders of 4/12 + fire: no 0. Source order of the inner cases swaps the 4/12 and 13/14 blocks.
- `sound_obj::HandleTrainStationSound_414710` (6) and `AmbulanceTask::UpdateState_4FB330` (2): both originals have the exit
  block right after the first jumper to it, with the remaining block copying it. dupB's first loop does that
  (`jmp L` forward to a block whose predecessor ends in jmp/ret: the block, up to its ret, is moved after the jmp;
  `Ped::PunchChar_467FD0` matches that way). C2's layout moves a jmp-ending else arm right before its target, so
  the exit's predecessor always falls through in ours. Tried for Ambulance: `HandleObjectiveState` once after the
  switch with `return` in the other paths (18), plus the car path or case 6 returning on its own (6-20), four
  case 3 shapes x two case 5 shapes x all 24 case orders (case order changes nothing). TrainCab: the play code
  after the if/else with early returns (6, same pre-dupB list as now).
- `Particle_4C::UpdateAttachedEmitter_state_9_10_53B670` (12): only the jitter/angle slot (0x10, original 0x12).
  An extra unused `Ang16`, `jitter` at function scope, `radius` declared first, `angle(field_0)`, `AddNormalized`,
  adding into `jitter`, a separate `Fix16` for the jitter: 12-119.

### Near-miss pass (ParticleManager / sound_obj / misc owners)
Scores are `sc.sh` lines.
- `Char::GetNextRotationToward_550F60` 452 -> 164: `kAng4_6FDB2E` is an `Ang16` and the unused step angle is
  `kAng4_6FDB2E.MultiplyByFix16_401CB0_ctor_ool(field_38_velocity)`. Initialised from an inline's return value the
  local lands in the temporaries area like the original's `v12` at 0xE (frame 0x28 -> 0x24); a named
  `Fix16 unused_vel` + `Ang16 v12(&unused_vel, 0)` gives it a named slot above the `u8` locals. Left: the
  original rotates the scratch registers from case to case (Delta args edx/eax, ecx/edx, eax/ecx; the sum in
  dx, cx, ...), ours uses the same ones in every case. Comparison forms, `Ang16(v12 + rot)`, operator vs
  `.rValue` arithmetic, a reference/temporary `v12`, a block scope: no change or worse; permuter 100 iterations
  nothing.
- `sound_obj::HandleVocalStreamSwitching_57DF10` 600 -> 254: control flow from the asm. Station restart after the
  `field_5500_prev_main_variant == field_54FC_main_variant` test (`if (!bStationChanged) { Update; return; }`, `else if (!bFast) { mode; return; }`,
  station code last), and the old position saved through `pos` before it is written to
  `RadioEmitter(...).field_18` (the original calls `GetVocalPosMs` before computing the emitter address).
  Left: the original lays the station block right after the `==` test and jumps back into it from the `!=`
  path; a goto into that block, two station copies, `(eq && !changed)` + `(eq || bFast)` (VC6 doesn't thread
  the re-test) are all worse. The original keeps 0/1 out of registers (ours keeps 1 in `ebx`).
- `ParticleManager` (53E450, 53F060): the 9.6f source (`velocity.RotateByAngle_40F6B0(rotation)`,
  `kAng1_6FD5CC.MultiplyByFix16_401CB0(...)`, `angle_1 + angle_2 - word.MultiplyByFix16_401CB0(Fix16(8))`,
  `-(velocity.x / 15)`) gives every inline decision the original has only with a larger caller: `inlsim --scan`
  needs +49..+76 size units for 53E450 and +80..+113 for 53F060 (then the out-of-line counts equal the
  original's exactly). Natural versions score 746/611 as is. 9.6f's 53E450 (0x48C9C0) aligns its frame
  (`and $-8,%esp`), so it had a `double`/`__int64` local that was optimised away: probably dead code that
  also explains the missing size. Not committed.
- `CarThreadTriggers::CheckThreadTrigger_5C8780` (84): 9.6f writes case 7's ped check out in full (no fallthrough into case 6), and the
  10.5 `jmp` into case 6 is a cross-jump of that copy. With the copy (and the case 3 car path as if/else, two
  `GetBasePointer` calls like the ped path) ours gets other registers in cases 5/6/7 and merges case 5 into
  case 3 instead (96). Not committed.
- `Ped::StartCrossingRoad_45E4A0` (414): 9.6f calls four helpers 0x433470/0x4334A0/0x4334D0/0x433500 (N/E/S/W)
  that take the ped's (x, y, z) and offset inside. Written as such they give the same code as the current
  offset arguments. Left: the original spills x/z and the by-value block lookups' arguments to stack temps
  (frame 0x2C vs 0x1C) and reloads x/z before each jump to the next test.
- `Particle_4C::UpdateSkidOrScrapeSpark_state_40_41_53A280` (166): only `this` in `edi` (original) vs `esi`;
  the original also copies the incremented sub state to `dl`. `++field_46_sub_state == 5`, `u8 sub = ++...`,
  half_w/half_h or pB4 at function scope: no change or worse.
- `Particle_4C::UpdateObjectBeamLink_state_38_538AC0` (493): the original reloads `ang` after the first
  `Multiply_408680` (its address escapes), ours CSEs `ang * 4` in `esi` across the call, and VC6 then merges
  the two cases' second multiply. A by-reference PolarToCartesian helper, one function-scope `ang`, `base` as a
  temporary: no change or worse.
- `sound_obj::HandleCarDoorSounds_4182E0` (286): declaration order of the locals changes nothing.
- `Frontend::SetupMenuStringsOptionsElements_4B0220` (254): `regsearch.py` finds no window limit that helps
  (127 -> 125), so the store order differs in the IL, not at a window break.
## Near-miss pass 2 (VC7/9.6f first, then VC6)
Scores are `sc.sh` lines (VC6 vs 10.5); `sc7` is `sc7.sh` (VC7 vs 9.6f).
- `PoliceCrew::TryDespawnInCarCrew_571A30` 129 -> 0 (**MATCH**): `Car* pCar` loaded inside each branch (9.6f) instead of
  once before `if (pGroup)`; the shared local let both compilers hoist `Get_F76` and moved the state tail.
- `RouteFinder::ShowJunctionIds_588620` 136 -> 0 (**MATCH**): 9.6f's `WorldToScreen_40CFC0` shape with two out
  pointers (file-local copy for this TU's constants) and `Fix16(pJunction->field_C_min_x)` at each use.
- `Ped::TaxiCustomer_AI_460820` 86 -> 0 (**MATCH**): VC7-guided rebuild (`Fix16 dx; dx = ...`, `field_150` re-read
  in the passed branch, `SetField238` before `field_150 = field_16C`, `Fix16 dist; dist = MaxAbs(...)` with the
  sprite fields read through `pTaxi->field_50_car_sprite`), the max written as a ternary inside the condition, and
  the abort code written twice (early `return` after the first copy) for the original's reload stub. The last
  register tweak (no `pSprite` local) came from the permuter in 101 compiles.
- `PoliceCrew::State5_PursueOrChase_572920` 142 -> 123 (sc7 381 -> 240): `field_0_car = 0` before the state
  store, `get_cam_y()` for the criminal's y, `field_278_ped_state_1` read directly in the loop test, status read
  twice, all four MaxAbs getters, `GetPedState_403990` in the enter-car test, `obj_43` with the `52` path written
  in both arms. Left: kill-char's `status == 2` block loses its `SetObjective` pair to `obj_28`'s copy (orig keeps
  the earlier one); `obj_28` polarity, `pPed` vs `gCurrentCrewPed`, merging cases 12/51: no effect. The inliner
  sends the wrong `Abs` out of line in kill-char's MaxAbs (nested budget 61 < 64). `inlsim.py --scan` asks for +20
  caller size, and `{}` padding there proves it (sc 123 -> 101), but no natural change gives it: `u8 status`,
  `else if`, `pCriminal` (no change) and `pPursuitTarget` (worse, 248) locals all failed.
- `PlayerScoreTracker::AwardPedKilledScore_592660` 269 -> 77: second switch with cases 9..20 first (layout), a `pCar ? model : 87`
  local like 9.6f, swat case store order (sc only). Left: the first switch's layout (army falls into the
  dispatch in 10.5 and 9.6f); all 8! case orders sampled (45 random), store orders from 9.6f: worse.
- `Garage::ParkCarAtDoor_534700` 116 (unchanged; sc7 575 -> 97): 9.6f store order, file-local
  `IsLongerThanOneBlock_447ED0`, no point locals, 9.6f operand order. 9.6f's `Fix16(y) - (d + w1)` is two subs in
  10.5 (kept `- d - w1`). Left: VC6 gives `w2` and `&field_38` swapped callee-saved registers; permuter 1700: 93
  with operand-order noise only.
- `Weapon::throwable_5DDFC0` 148 -> 0 (**MATCH**; sc7 391 -> 124): one `speed = e74 + (a3/60) * (cf0 + e80)` per
  branch, `!vector.IsNull_420360()` (reads `FIX16_POINT_ZERO`), and `field_24_pPed->field_21C_bf.b22 = true` written
  in both arms of the reload-speed `if` instead of once after it (permuter, 164 compiles). That one store moved the
  constant 1 into `bl`, which was the 141-point register difference. VC6 doesn't merge the two identical stores.
- `Map_0x370::IsProbePathClear_4E5640` 257 -> 233: `Fix16 distance; distance = GetLength()`, zero stores in source order.
  Left: stack slots (pos_diff and the subtraction temporaries). VC7 prefers the initialised form (263 vs 363).
- No change: `Char::UpdateAnimState_546360` (`(u8)` ternary forms; `kAng180 + field_40` load order),
  `HandleCarImpact_5538A0` (zero register in `ebx`), `CarAI::DetectCarAhead_44D1D0` (north/east tail keeper),
  `NetPlay::ReceiveGameMessage_521890` (loop forms: `for(;;)` differs from `while(1)`, none closer).

## Particle pass (9.6f unpaired counterparts)
Scores are `quick_score.sh` lines. `match_96f.json` lacked the 9.6f copies of several Particle functions; found by
address order and callee overlap: `PoolUpdate_53D260` -> 0x490760, `UpdateObjectBeamLink_538AC0` -> 0x48F230,
`EmitElectricArcParticle_540320` -> 0x48DDC0, `UpdateSkidOrScrapeSpark_53A280` -> 0x48BEE0 (size 0x38b),
`UpdateSimpleBallisticMotion_53ABA0` -> 0x48C270, `UpdateLargeBallisticDebris_53AE60` -> 0x48C3E0,
`UpdateDebrisArc_53B1A0` -> 0x48C590, and probably `UpdateCollisionBurst_53BAC0` -> 0x490130 (size 0x628).
- `Particle_4C::PoolUpdate_53D260` 112 -> 0 (**MATCH**). The only difference was the constant 1 kept in `bl`
  (`timer = 1` store and `return 1`) in the four animation cases. VC6 counts the uses of a constant before it
  merges identical code, and 4 more byte uses were needed (k extra `x = 1` stores: 3 no, 4 yes; a dword use makes
  it `mov $1,%ebx` instead). `-= 1`, `+= 1`, `x = x - 1`, `>= 1`, `(u8)1`, `true`, a `u8 one = 1` local all count
  0 (folded first). Writing the frame-delay condition as `if (sub < 6) timer = 1; else if (sub > 10) timer = 1;`
  adds one store per case and VC6 merges the two branches back: 0. Two separate `if`s don't merge (86).
  Duplicating whole case bodies per label is not merged either (392/1026). Same trick as
  `Weapon::throwable_5DDFC0`.
- `Particle_4C::UpdateSkidOrScrapeSpark_state_40_41_53A280` 166 -> 0 (**MATCH**). 9.6f 0x48BEE0 reads the car box
  through `GetCarWidth_48A930()`/`GetCarHeight_48A950()` (9.6f 0x48A930/0x48A950, `GetWidth_420740`/`GetHeight_447E70` inlines)
  instead of `field_50_car_sprite->field_C_pCollisionShape->field_0_width`; with the inlines `this` goes to `edi`
  like the original and `half_w` to `esi` (166 -> 66). Then `u8 sub = ++field_46_sub_state;` (66 -> 0): the copy
  (`dl`) outlives the stored value (`bl`, reused for the angle). With the old register layout the same spelling
  scored 240, which is why it was rejected before; `s32 sub` keeps 66. `IsDespawning_4215B0()`, an `Ang16 angle`
  declared after `Remove_477B00` (9.6f default-constructs one there), `corner` declared after the call: no change
  or worse.
- `ParticleManager::EmitElectricArcParticle_540320` (20, was 12 by the old count): the 9.6f copy (0x48DDC0) has the same
  shape (`Fix16(s16)` ctor 0x401AE0 for both rng values, `MultiplyByFix16_401CB0` result copied into `angle`,
  `RotateByAngle_40F6B0(angle)`, `SetBlendAndAlpha_4337D0(2, 20)` for the `0xA2` store, now written that way). Left: the
  original copies the raw rng result (`mov %eax,%ecx`) and sign-extends it after loading the word
  (`movswl %cx,%ecx`); ours extends in place and loads the word into `ecx`. `Fix16((s32)rng)`, an `s16`/`s32`
  helper parameter, `s16 r` local: the register choice becomes right but the `Ang16(Fix16*, 0)` ctor tail changes
  (product stored before the pushes, 26-42; `regsearch.py`: not a window-limit effect). `Fix16(Ang16(rng).rValue)`
  gives everything but a 16-bit struct copy `mov %ax,%cx` for the 32-bit `mov %eax,%ecx` (16). Swapping the operand
  order inside `Fix16::operator*` changes nothing (VC6 canonicalises it). Permuter 600: nothing.
- `Particle_4C::UpdateAttachedEmitter_state_9_10_53B670` (12): 15 more forms of the jitter block. Both named `Ang16`s
  pack into one dword in ours as `jitter` 0x12 / `angle` 0x10; the original has the live object in 0x12 and a dead
  2-byte one in 0x10. `Ang16 angle(a.rValue + jitter.rValue, 0)` (12), `field_0 + jitter` passed as a temporary
  (165, frame +4), `jitter = Ang16(field_0.rValue + jitter.rValue, 0)` (28-72), `angle` declared first (52, VC6
  then stores the default ctor's 0), `angle.rValue += ...; Normalize_406C20()` (13, the ctor's inline Normalize
  copy and the explicit call become different symbols).
- `ParticleManager::EmitBloodBurst_53E450` (325): `inl.sh` shows one inline decision off: `Fix16(word) * Fix16(8)` is
  inline, the original calls `Multiply_408680`. Through `MulAng16_401CB0(kAng1_6FD5CC, Fix16(8))` (9.6f's shape) it
  goes out of line but the score gets worse (405). The frame is 0x58 vs 0x68 and the original zeroes a third dword
  at entry (0x7C) that ours doesn't have; 9.6f (0x48C9C0) counts the loop down (`count = 6; ... while (--count)`)
  and keeps the two `15` divisors in dword locals (10.5: `edi`), both already the same in ours. Loop forms,
  `Fix16 zero(0)` locals, `Fix16(0, 0)`, a dead `f64` local: no change.
- `Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0` 562 -> 463: the original calls `Abs_436A50` once
  (`compare_callees_multiset.py`), so `GetLength_OOL_6FD49C` has the first `Abs` (x == 0) inline and the second
  out of line, like `MinDistanceToAnySpriteBBoxCorner_5A22B0`. The original also keeps the two
  `RecordWeaponHit_512C00(id, 194/198, 1)` calls separate (`push $1` hoisted, the id loaded into `eax`/`ecx`),
  ours merges them into one. Left: stack slots and frame from the start; 9.6f copy probably 0x490130.
- `Particle_4C::UpdateObjectBeamLink_state_38_538AC0` (493): not attempted this pass; 9.6f copy 0x48F230.
## DrawGradientSlope* (MapRenderer, Oct 6)

Scores are `quick_score.sh` lines. `DrawGradientSlopeNorthwards_4F0420` 399 -> 0 and `Westwards_4F22F0`
617 -> 0 (**MATCH**), `Southwards_4F1660` 356 -> 8, `Eastwards_4F33B0` 524 -> 16. What it took, in order:

- `u16 side_word` block-scoped (one per `if (gBlockX) { if (gBlockY) {` block): the original reuses its
  slot for the lid temporaries, so the frame is 0x14, not 0x18.
- The coordinate adjustment before the `side_word` assignment, written `gXCoord = gXCoord + k` /
  `- k` instead of `+=`/`-=`. The statement order keeps `eax` (the side word) live across the add, so
  the add uses ecx/edx. The operator form matters for the **inline budget**: `operator+`/`operator-`
  (52 each, six sites) use up what `+=` (free) does not, and the last `ProjectVert_4EB940` call's two sums
  then go out of line as `Add_408660` calls, as in 10.5 (`inl.sh`: budget 317 -> 65 before that site).
- Lid colour: `u16 colour_sel = (gLidType >> 10) & 3; if (colour_sel == 0) colour = field; else colour =
  GetColour_4F0BD0(colour_sel);` (16-bit compare, `and $0xFFFF` before the call, field in the fallthrough).
  A ternary changes the inlining (221); a nested block for `colour` changes nothing.
- Two bugs: Northwards' right side word is `| 0x1000` (was `| 0x10`), Eastwards' lid flag is `| 4`.
- The inlined `ProjectVert_46BC70` x/y lines: both operands converted through an `f32` local with
  parentheses (`Fix16ToF32_Rounded3` / `Rounded2`). regsearch had said window 35 (the first lid else
  branch) needed ~10 more nodes, and the `idiv`/`fmuls` order needed a node *between* `fildl` and `fmuls`
  (the f32 local), not after. The heavier operand is loaded first, and that order differs per function
  in 10.5 (N, W: x first; S, E: field_60 first; the out-of-line 4EB940 copy: field_60 first). With equal
  weights VC6 breaks the tie by something in the function's context that we don't reproduce for W (3 of
  4 agree with a plain body; renaming the function, the lid flag constant, the colour field, and the
  single side blocks' order don't flip it, dropping the first block does). So S and E have their own copy
  (`VertProjector3`, field_60 heavier). Left for S (8) and E (16): `fildl y` one or two integer
  instructions later than the original in the y line after the next vertex's `idiv`, and the final `fstps`
  sunk below the next call's `add`/`mov`/`push`. Tried ~40 conversion-form combinations (parens 0-5,
  one or two f32 locals, `(f32)` casts, different forms for the x and y lines): best stays 8/16, and the
  forms that help E (R1/Q1: 12) hurt S (32).
- `ProjectVert_4EB940` 22 -> 4: the same conversion forms as the S/E slopes (`Fix16ToF32_Rounded2(xpos) *
  Fix16ToF32_Rounded3(field_60)`, field_60 first as in 10.5) and `Fix16ToF32_Rounded` for the x/y
  conversions in `set_vert_xyz_relative_to_cam_inlined` (puts the index `mov %ecx,%eax` behind the z
  temp store). Left: `pop %ebx` before the y line's `fmuls 8(%ecx)` instead of after it. The y line's
  node count (0-3 parens, with or without the f32 local, x and y lines separately) doesn't move it.
- `MapRenderer::Draw_4F6A20` 448 -> 442, but the logic now follows 10.5: `x_semi_distance++` when
  `(max_x - min_x) % 2 != 1` (the increment was commented out, and the test was on the half-width), the
  block loops start at `semi_distance - 1`, the four `AddToDrawList_46BB90` calls go right/down, left/down,
  right/up, left/up, and the z factors are `cam.z + Fix16(8 - zLayer)` (the `- Fix16(zLayer) + Fix16(8)`
  form folds differently). Left: zLayer in `ebp` instead of `ebx` from the top, `Fix16(zLayer)` kept in a
  register instead of a spill slot (frame 0x24 vs 0x20), the lights block's tail duplicated into the loop
  init, the first inlined `AddToDrawList` storing y through the `lea`'d pointer. Indexed stores in the
  helper (746) and `Fix16(gZCoord_6F63E0)`/`Fix16(gZCoordTop_6F62B0)` for the z factors (728) are worse.
  Oct 10 (agent map7, 442 -> 204): the original's block loops are fully strength-reduced (`max - rel` and
  `min + rel` both as induction variables, the loop variable turned into a `rel + 1` count-down), which
  VC6 only does when the coordinates are written in the calls (`AddToDrawListByVal(this, max_x - xpos_rel,
  max_y - ypos_rel)`; with `xpos_right`/`ypos_upwards` locals it reduces one IV per loop and keeps `jge`;
  a file-local by-value inline, since the header's `s32&` parameters can't take rvalues): 286. Z factors
  as `cam.z - Fix16(zLayer) + Fix16(8)` with `s32 top_layer = zLayer + 1` shared by the `gZCoordTop` store
  (`Fix16(zLayer + 1)` folds to `(7 - zLayer) << 14`): 220. `min_x` before `max_x` (and y) and named
  `half_x = layer_row_width / 2` / `half_y`: 204. Left: the top's allocation (zLayer `ebx`, the
  `zLayer << 14` CSE spilled to 0x28 so the column width keeps `ebp`; ours keeps the CSE in `ebp`,
  coalesced with zLayer's `shl` in place, and spills the column width), the rotated `mov 0x14(%esp),%ebp`
  reload on the inner loop's back edge, `lea -1(%eax),%ecx` in the draw loop. No effect:
  `Fix16(gZCoord_6F63E0)`/`(u32)`/raw `<< 14` for gZCoordFp, a `layer_z` local, `/=`, a `count` local.

## Police_38 / CarPhysics pass (9.6f first)
Scores are `quick_score.sh` lines (10.5) and `permuter_score.py --96f` lines (VC7 vs 9.6f).
- `CarPhysics::UpdateZPhysics_55AD90` 84 -> 0 (**MATCH**), 9.6f 258 -> 24 first. 9.6f 0x4A2240 settled:
  `field_6C_cp3` read directly everywhere (no `cp3` copies, no reference: a function-scope `Fix16&` hoists the
  `lea` in VC7), `g_air_z_vel_6FE0AC * a2` (global as left operand), `pCar->IsFlagSet_411930(0x2000)`, the slope test
  as `!(slope && frac != 0 && zpos <= cp3 + k)` (9.6f calls `not_equals` then `<=`), `GetFracValue` as the 9.6f
  static `Fix16::GetFracValue_42A630(const Fix16&)` (a file-local static with the same body changed VC7's register
  allocation: it has to be a class member), and `ComputeSlopeCorrection_55AB50` with two real outputs: the old
  code overwrote the parameter. For 10.5 the parameter is `Fix16 a2_ = a2` at the top (so it lives in `ebp` from
  entry) and its dead stack slot is the second output (`&a2`), giving the original's single `push ecx` frame.
- `PoliceCrew::State6_ShutDown_574720` (46, 9.6f 78 -> 0 with `u8 i = 0` at the top and
  `get_objective_403A80()` for the first objective test; the getter is applied, same 10.5 code). With the index at
  the top VC6 makes `ebp` a zero register (128). Probing it: changing any one of the zero stores (`i = 0`,
  `field_60 = 0`, `field_28_state = 0`, `gCurrentCrewPed = NULL`, either `gPoliceCrew_Unused_6FEB48 = 0`) to a non-zero value
  removes `xor ebp,ebp`; the enum zeros pushed to `SetObjective*` and the `char_type field_29 = 0` store don't
  count; a zero store inside an inlined helper still counts; `bool`/`char_type` typing of `gPoliceCrew_Unused_6FEB48`, `true`,
  `!= NULL`, `while` loop, inverted if/else, statement order: no change. So the original has one zero store fewer
  in VC6's count with the same code; not found. A dead `u8 x = 0` at the top is eliminated.
- `PoliceCrew::State5_PursueOrChase_572920` (275, 9.6f 73): the 9.6f gap is only VC7 keeping the kill-char
  `status == 2` SetObjective pair as the surviving copy (ours jumps to obj_28's copy at the end); 10.5 keeps that
  copy too (case 12/51 and 28 jump into kill-char at 0x4ba). The 10.5 diff is the `MaxAbsDistance` cut-off:
  the original inlines Abs(dx) with its negate, calls `Negate_4086A0` for Abs(dy) and `Max_44E540`; ours sends
  both negates out of line. `inlsim --scan`: +144 caller size, or exactly one top-level inline site fewer after
  the MaxAbs call (nested budget 5166/18 = 287 vs 271). All 18 later sites are 9.6f calls, so none can be a
  field access. `pPed = gCurrentCrewPed_6FEDDC` reassignments (folded, no change), `pPed->SetObjective2` in the
  pair (198/446), inverted `if (!criminal)` or a ternary for `field_8` (292/290, 9.6f worse).
- `ComputeCollisionImpulse_55F3B0` (68, 9.6f 520): the natural 9.6f form (operators, `DotProductInlined`,
  `Square_49E0E0`, `Dir * (vel / mass)`) scores 470 against 9.6f and 348 against 10.5: 9.6f's `IsNull` returns
  `int` (0x420360, `test %eax`), its `DotProduct_49E500` is a static with two by-reference points and a hidden
  return, and the sums are evaluated right operand first. Not finished.
- `PoliceRoadblock::CreateRoadblock_575FF0` (435), `ApplyImpactForcesAndDamage_55FA60` (179),
  `ProcessGroundCollisionAndSurfaceType_55B970` (210): not attempted.
## Ped.cpp / sound_obj.cpp pass with the unpaired 9.6f counterparts (Oct 6)
Scores are `permuter_score.py` lines (10.5) and `--96f` lines (9.6f) unless noted.
- `Ped::BusCustomer_AI_461290` 12 -> 0 (**MATCH**; 9.6f 0x4427E0: 128 -> 14). 9.6f shape: case 38 holds a full
  copy of case 34's "leave bus and flee" block (VC6 tail-merges them), `SetField238_403920` /
  `set_occupation_403970` / `IsDrivenByPlayer_4118D0` inlines. The two eax/edx swaps (`field_150` pointer, door byte)
  disappeared with the duplicate block; the merge then kept case 38's copy until case 34 was written as if/else
  (`if (36 && status) { block } else { pCar_ && IsDespawning ... }`): the copy whose block is a jump target is the
  one dropped, so case 38's then-arm copy is the one that jumps forward. Case 31 got its own despawn check
  instead of the goto into case 34.
- `Ped::FindBestTargetPed_466BF0` 86 -> 0 (**MATCH**; 9.6f 0x437BE0: 50 -> 47). Two IsSpriteInView calls (the
  shared `push $1` is VC6 hoisting the identical heads, a ternary argument pushes the 1 after the join). The
  shared `return 0` block sits at the first `return 0` in source order, so the dz / same ped / distance early
  returns became one `&&` condition and the IsSpriteInView arm's `return 0` is the first. The `switch` on the
  sprite type is guarded by `if (pNear)` with the final `return 0` after it: with `switch {...} return 0;`
  VC6 lays the trailing `return 0` out right after the dispatch (`dec; je PED; [ret 0]`) and that fall-through
  copy wins the merge; `default: return 0;` alone leaves the car case falling into the epilogue, so the
  epilogue isn't moved into the return-0 block (`return pBestPed` then gets its own copy). Only the permuter's
  COMDAT `Max_41E130` penalty remained (4); the build verifier accepts it.
- `sound_obj::ProcessOtherObjects_41F520` (4, unchanged; 9.6f 0x41A3C0 is far: Fix16 ctor/div/mul calls for the
  constants). Fire merges into whichever of the identical 4/12 and 13/14 blocks is later in layout (13/14 first in
  source: fire -> 4/12 but the blocks swap); the original keeps both blocks, fire in 4/12 (first). Inner case
  orders, `default` position, fire after the explosion case, statement orders (stores stay in source order, so no
  order gives identical post-scheduling blocks): no 0. Permuter 2500: 4.
- `Ped::HandlePedHitByObject_45D000` (74, unchanged; 9.6f 0x441A30 added as pair) and `IsPedAThreat_465D00` (142;
  9.6f 0x4371D0 added, 604). Left in 45D000: inside the inlined IsPedAThreat, the first
  `IsRespectNegativeForPlayer(player->field_2E)` site goes through a stack byte temp in the original (a `u8` local
  or `get_idx_4219D0()`, as 9.6f calls it at both sites), and the `MaxAbs <= kFpOne` compare has eax/ecx
  swapped. A getter or `u8` local at the first site makes the two IsRespect blocks identical and VC6 merges them
  (203); `pMyGang->` instead of `this->field_17C_pGang->` (187-237) and the gang block restructured in 9.6f order
  (256, 9.6f 530) are worse. 9.6f: `MaxAbsDistance_4614E0` is `MaxAbsDistance_42A6B0`, the 9.6f source uses the getter.
- `sound_obj::HandleVocalStreamSwitching_57DF10` 254 -> 294 but 9.6f 0x4B25D0 600 -> 328: the parameter is used.
  `0x18(%esp)` after the prologue (push ecx + 4 saves) is the argument, and every `test %al,%al` before
  `SetVocalSpeed` reloads it: `if (bFastForward)` doubles the speed, the local `field_54FC_main_variant == 1` is only
  PlayVocal's append flag. With that every instruction matches and the constant-1 `ebx` is gone. Left: the
  original merges every duplicate tail into the first copy (`Update; ret`, `push 0; SetVocalPosMs ...`,
  `xor edx; div`), ours into the later ones, so the `!changed` Update stays in place and the station head isn't
  moved up into the `jmp STATION` slot. Tried: `char_type bFast`, a separate `bAppend` local, `eq ? changed :
  bFast` ternary (384), two flat `&&` tests (372), `!=` test first (288), two station copies (388, 508).


## char.cpp / ExplosionPool_3D4 pass (9.6f first)
Scores are `quick_score.sh` lines (10.5) / `permuter_score.py --96f` lines (VC7 vs 9.6f). No new match.
- `Char::HandlePedCollision_548BD0` (16): the two spots are `kAng180 + atan2` at the type 5 / 3-4-6 site
  (original `mov kAng180,%cx; add (%eax),%cx`, ours loads the result first) and `kAng16_6FD888 + angle` in
  `TurnBy16Deg_548BD0` (`lea (%edx,%eax)` vs `(%eax,%edx)`). Operand order at the site (both ways), the
  result in a named `Ang16`, `atan2() + kAng180` with/without `Normalized_406C20()`, `angle + word` in the
  helper, the sum written out at the call, and `EXTERN_GLOBAL` declarations for `kAng180_6FD936` /
  `kAng16_6FD888` (the 2-byte-global quirk): all 16 or worse (84-184). Value numbering ("the operand numbered
  later is loaded first") does not explain it: the atan2 call result should always be the earlier value.
- `Char::TurnToFreeAdjacentFace_54C3E0` (58, 9.6f 183): the paired 9.6f 0x4994D0 is a different function (a switch on the
  face comparing `field_40` against four angle globals, then 0x491F10/0x4725B0); the pairing is wrong, so
  9.6f gives no shape for this one.
- `Char::UpdateWalking_54DDF0` (188, 9.6f 982): only two real spots, the rest is jump-offset noise. (1) the
  `pAhead` block type: the original loads `gMap` into `edx` before pushing z and re-tests `bl` after
  `and $3` (the written-out ternary, the `GetBlockTypeAtCoord_420420` inline (204), an if/else with the null
  case first, a `u8` temporary (705): no change). (2) the conveyor adds: the original loads `Saved_Xpos`
  before `field_4C_conveyor_dx` (both `+=` orders: no change). 9.6f default-constructs the two `Ang16`s and
  builds two zero `Fix16` pairs up front (frame 0x30 vs our 0x24); not pursued.
- `GetNextRotationToward_550F60` (164, 9.6f 437), `ExplosionPool::FreeLowestPriority_543690` (12, 9.6f 16): looked at only; the
  10.5 diffs are the per-case scratch-register rotation / the `edx`/`eax` temp swap already in the notes.

## winmain / PlayerScoreTracker / misc owners pass (9.6f first)
Scores are `quick_score.sh` lines (10.5) / `permuter_score.py --96f` lines (VC7 vs 9.6f). No new match.
- `SetWindowedMode_5D9510` (14 / 14): both compilers put `push $0x316` before the height arithmetic in the
  original and after both size expressions in ours, so it is source shape, not scheduling. Tried: the
  original's evaluation order (`window_height - top - bottom + top + bottom`, 34: swaps the two RECT slots),
  WinMain_5E53F0's matched form `w + (r - l) - (r - l)` inline (14) and as `s32 w, h` locals (85), the flags
  as a `UINT` local or as `SWP_*` names, both RECTs declared at the top, the call result in a `BOOL`, the
  sizes through file-local inline helpers (34): nothing moves the push.
- `PlayerScoreTracker::AwardPedKilledScore_592660` (77 / 222): 9.6f 0x4B7EB0 lays the whole non-network block (occupation
  switch with the kill-type switch inside it, flag stores tail-merged across cases in the order
  bFbi, bCop, bSwat, bArmy, bGangA, bGangB) *after* the scoring block, jumping back to it; the French test
  calls `get_occupation_403980` once per compare. Writing every case's six flag stores in that fixed order
  is worse (260 / 300), with the per-compare getters 260 / 232. The current (tuned) store orders stay.
- Triage by real (non-jump) differing lines: `InputDevices::read_input_device_498DA0` 104 (53 lines, all
  stack-slot shuffles of the four input dwords, see its entry), `Object::HandleSpriteZCollision_5238B0`
  146 (82, the `field_50 == 1` branch and tail layout), `NetPlay::ReceiveGameMessage_521890` 168 (115,
  `call *%edi` through a register and base/index order in `0x760(%esi,%ebp)`). `TagGameHudUpdate_4DADA0`
  (54 / 58): the first-flash block layout, already covered in its entry.

### SpawnTrainsFromStations_578860 (Oct 6)
- 10.5 601 / 9.6f 877. The call sequence matches 9.6f 0x4AFE20 one for one. `SpawnCarAtCorrectZ_Scaled` exists only
  because this TU's copy of the spawn scale constant is `kFpOne_6FF07C` (9.6f's `SpawnCarAtCorrectZ_426E40` reads one
  global, 0x5E4D4C, and takes the rotation by value). The plain inline with a per-TU `CAR_6C_SPAWN_SCALE` define
  (like `FIX16_POINT_ZERO`) gives 9.6f 747 but 10.5 935: the frame grows 0x68 -> 0x78 (by-value `Ang16` copies and
  `temp_z`), so not applied.
## Ped.cpp / sound_obj.cpp / Car.cpp, second pass (Oct 6)
- `Ped::ComputeAimAngle_45C9D0` 12 -> 0 (**MATCH**; 9.6f 0x43E3A0 16). `field_130` stored in each arm as 9.6f
  does. The old note that per-arm stores copy the return tail predates the `Marker_<addr>_fpo` fix: the tail is
  21 bytes with the `[esp+x]` SIB bytes counted, so dupB jumps to it.
- `Ped::MeleeAttackStateMachine_46B670` 442 -> 454 lines, structure 44 -> 54, 9.6f 0x4436A0 182 -> 104: shape from
  9.6f (hurt blocks `IsField238(2) && mugger` with one TakeDamage else; health >= 20 nested with two TriggerVoiceEventRateLimited_433E50
  sites, which the 10.5 asm shows too; knock-out tails `network ? Kill : (b5, Set_F250(18))`), and the
  punch-to-death fallthrough bug is gone. Left: the original keeps two mugger (AddCash) blocks, the first hurt
  block's copy merged into the else-if's; VC6 merges all three of ours into one. Hurt block as `&&` in the health
  branch too: structure 74.
- `sound_obj::ProcessPoliceRadioWordsPlayback_427220` (4; 9.6f 0x41C000 40): 9.6f has no dead load at all, so
  the `cmp $0xF,%al` before the load/store is a scheduler move: the dead local isn't volatile. Unexplained how it
  survives dead-store elimination.
- `TrafficSpawner::SpawnTrafficCar_582480` (8): 9.6f 0x4B34E0 writes cases 1 and 2 identically (`if (!field_8) {+1}
  else {-1}`), so the earlier 64 x 64 polarity/order search covered the real shape; the survivor of the two `-1`
  label blocks (original: case 1's) stays unexplained.
- `Ped::GotoAreaByAnyMeans_469060` (30): `cmp %bl,%al` (bl = 0) on the FindNearbyTileMatchingSlopeType result at
  both sites, ours `test`: a `char_type` return type, `!= 0`, a `u8 bFound` assigned in the condition: no change.
  kill_char_20's MaxAbsDistance loads the target's y first: getters (348) and a cached `pTarget` (no change).
- New pairs scored: `Ped::CalcApproachPointNearTargetPed_4645B0` 266 / 9.6f 842, `Ped::IsThreatToSearchingPed_4661F0` 418 / 1759,
  `AttackTargetStateMachine_46D460` 46 / 307, `StartCrossingRoad_45E4A0` 414 / 166, `IsPedAThreat_465D00` 142 / 604,
  `Car::HandleCarHitByObject_43F130` 882, `CarThreadTriggers::CheckThreadTrigger_5C8780` 84 / 422, `SpawnCarOnRoadNetwork_4458B0` 469 / 855.

## Weapon.cpp / sprite.cpp / Ped.cpp helper-variant pass (Oct 6)
- `Sprite::Draw_59EFF0` (104; 9.6f 0x4BE060 388): 9.6f calls all three helpers as functions (`sub_4BA4D0` x4,
  `sub_4B9BC0` x2, `sub_4B9C70` x1), so they existed. `ProjectWorldPointToScreen_4BA4D0` compiled with VC7 against
  9.6f 0x4BA4D0: the body is the same (VC7 keeps the reciprocal in a temp either way; an explicit `f32 z` local
  changes nothing for VC7 and makes 10.5 worse, 158). 9.6f passes `zpos` on the stack (`ret $4`, `lea 0x18(%esp)`
  before its ToFloat) with the other two arguments in registers, so the original took `Fix16 zpos` by value: the
  helper's 9.6f diff goes 74 -> 62 (frame and VC7's register convention left), Draw's 10.5 score stays 104. So
  the remaining 10.5 difference is only the x87 window problem already documented.
- `Weapon::TraceBeamToHitTarget_5DE4F0` (222) has no 9.6f counterpart: 9.6f 0x4CE970 (throwable, 0x5CC bytes) runs straight into
  0x4CEF40 (ShockPedsAroundSprite_5DF270), so the electro-baton beam code between `throwable_5DDFC0` and `ShockPedsAroundSprite_5DF270` is new in 10.5.
- `Ped::CalcApproachPointNearTargetPed_4645B0` (266; 9.6f 0x436BF0 842): 9.6f calls `PolarToCartesian_41FC20` x4 (cross-jumped from the
  per-case sites), `compound_add_41FA70` x13, `angle_plus_40E5A0` once (case 2 is `angle = kAng180 + angle`) and
  `ctor_40E590` once. The real `Ang16::PolarToCartesian_41FC20` at every site: 10.5 409 / 9.6f 487; plus
  `operator+` in case 2: 892 / 475; `angle = rotation; angle += kAng180;` for the first assignment: 612 / 846.
  The per-site variants encode the 10.5 inline budget (inl.sh: Normalize goes out of line at nested budget
  52-63 and inline at 67+), so this needs the budget tools, not shape changes.
- `Weapon::fire_truck_gun_5E0E70` (10): unchanged, no 9.6f pair (the function is new in 10.5 or renamed).
- `Ped::HandlePedHitByObject_45D000` scores 137 after the merge (74 before; the merged fix16/ang16 header changes
  moved the inlined IsPedAThreat code).

## Particle pass 2 (9.6f first, bracketed pairs)
Scores are `quick_score.sh` lines (10.5) / `permuter_score.py --96f` lines (VC7 vs 9.6f).
- New 9.6f pairs by address bracketing between the paired neighbours (added with `add_96f_target.py`):
  `EmitWaterSplash_53F060` -> 0x48D1F0, `EmitFlameStreamSegment_53F4C0` -> 0x48D4E0,
  `EmitFireTruckSprayParticle_53FAE0` -> 0x48D8B0.
- `ParticleManager::EmitWaterSplash_53F060` 458 -> 0 (**MATCH**). The plain 9.6f form: `word.MultiplyByFix16_401CB0(
  Fix16(rng))`, `(angle_1 + angle_2) - word.MultiplyByFix16_401CB0(Fix16(8))`, `RotateByAngle_40F6B0`, a count-down
  loop (`for (count = 6; count != 0; count--)`), `DivideInt_53E860(15).Negate_4086A0()` for the New_53E3C0 args.
  That scored 2: the rotations' x_old negate was the COMDAT copy of `operator-` while the arguments called
  `Negate_4086A0`, and the two are not folded in our build (the build verifier failed on it). A file-local
  `RotateNegExport_` (operators inline, `x_old.Negate_4086A0()`) gives one symbol for all three: 0.
  `-v.DivideInt(15)` instead inlines the negates (563); `RotateByAngle_NegOOL_40F6B0` changes the budget (433).
- `ParticleManager::EmitBloodBurst_53E450` (325 / 317): the same plain form scores 524 / 251; with `RotateNegExport_`
  646. Its original frame is 0x68 vs our 0x54-0x58 and 9.6f (0x48C9C0) aligns the stack (`and $-8`) and keeps the
  two `15` divisors in dword locals before the loop: it has locals we don't see.
- `ParticleManager::EmitFlameStreamSegment_53F4C0` (710 / 595 -> 685 / 572 with `PolarToCartesian_41FC20` as the real
  call, `vector += vector_2 + get_x_y()`, `SetNoLighting_4337F0()`): 9.6f constructs only `Ang16 angle` up front
  (no `Fix16_Point(Fix16(0), Fix16(0))`), builds the New_53E3C0 x/y as two `Fix16(0)` locals, and the car branch
  `Fix16(0)`s in place; not rewritten.
  - Oct 9 (151, unchanged): the plain `pos += offset + pSprt->get_x_y()` / `ped_offset = ped_offset + ...`
    (9.6f `sum_40F5C0`) gets no EH stores around the operator+ call in the real (no-PCH) build: the operator's
    copy is compiled after `GunMuzzelFlash_53E970`. `quick_score.sh` compiles with `/YX` and keeps the stores
    (694 vs 725 with `NO_PCH=1`), so score EH-store questions with `NO_PCH=1`. With the plain operator 50
    `(void)0;` pads give 0; it needs caller size +91..+320 (first car rotation: nested `(B-141)/31` must reach
    57). Code-neutral gains found: `GetType_416B40()` +2, `vel = Fix16_Point(0, 0)` for the two re-zeroing
    stores +22, the named `get_x_y_443580()` (no site, no 58 charge; then +40 is left). `__forceinline
    Fix16_Point()` leaves +7 (0 with the `vel` assignment) but breaks 21 matched functions in other TUs
    (fullexp), so the ctor is charged in 10.5. `SetNoLighting_4337F0()` adds a site after the rotations (worse);
    the 9.6f operand orders (`vec_x + field`, `kFpPoint1_6FD2E8 + kFpPoint02_6FD468`) are neutral only once the budget is
    right. Extra points copy-initialised from `vel`, or built from uninitialised locals, keep their stores.
- `ParticleManager::GunMuzzelFlash_53E970` (428 / 933): 9.6f has no unused sin/cos multiplies in the car branch (ours
  needs them for the 10.5 Multiply count), `AsCharB4_40FEA0()` inline in the `offset + ...` expression (579 /
  933), removing the multiplies 998 / 841. Not pursued.
- `Particle_4C::UpdateObjectBeamLink_state_38_538AC0` 493 -> 343 (9.6f 881 -> 436), see the commit: 9.6f's
  0x48A270/0x48A250 as `Fix16_Point::MaxAbs_48A270` (with `Abs_436A50`) / `DivideAssign_48A250`, `SetXY_432860`,
  point operators, `delta.atan2_40F790()`, `SetBlendAndAlpha_4337D0(2, 20)`, u8 `Fix16(field_46_sub_state)` radius.
  The case bodies keep `NormalizedAng` + `MulInto` (SetFromPolar inline: 578). Left: frame 0x5C vs 0x54 and the
  slot order of i/segments/the points; `Fix16_Point_POD target` + a named `Ang16` for the atan2 result give the
  original's frame size by accident (Ang16 temporaries) but not the layout (351).

## Small-WIP pass (Oct 6, agent/small)
Scores are `quick_score.sh` lines. One new match: `LightIntensityRadius::SetRadius_5C5CD0` already compiled to
the original's 26 bytes, it only had no `target_asm.json` entry (disassembled 0x1c5cd0 from `10.5.exe` by hand).
- `PedGroup::DestroyGroupArray_4C8E60` (12, the `_$E` atexit destructor of `pedGroups_67EF20`): VC6 does map the special name
  `__ehvec_dtor` to `??_M`, so `void __stdcall __ehvec_dtor(void*, unsigned, int, DtorFn)` declared in a .cpp
  compiles `__ehvec_dtor(pedGroups_67EF20, 0x44, 20, (DtorFn)0x4CB870)` to exactly the original's five
  instructions. But the mangled name follows the declared pointer type: the CRT defines `??_M@YGXPAXIHP6EX0@Z@Z`
  (`P6E` = thiscall pointer) and VC6 has no `__thiscall` keyword (`C4234`, the keyword is ignored, `_thiscall`,
  `__pascal`, `__fortran`, `__fastcall`, `__stdcall` give `P6A`/`P6I`/`P6G`), so ours is the unresolved
  `??_M@YGXPAXIHP6AX0@Z@Z`. VC6's link.exe has no `/alternatename` (LNK4044). A destructor's address can't be
  taken either. Dead end from source without a tool change.
- `DoorPool::dtor_49D570` (92): the dropped EH frame reproduces in a 12-line TU: a member array of a class with
  an out-of-line dtor plus `delete` of a pointer whose class has an *inline* dtor, after `#include <new>`; with an
  out-of-line pool dtor the frame stays. In DoorPool.cpp `<new>` comes through Garage.hpp -> ... -> Ped.hpp
  -> char.hpp -> sprite.hpp -> gbh_graphics.hpp -> d3ddll.hpp -> DmaVideo.hpp (`<set>`, `<vector>`), so dropping
  the Ped.hpp/Object_5C.hpp includes doesn't help. `#define _SET_`/`_VECTOR_` before the includes removes the
  frame problem in the test TU but DmaVideo.hpp's `Renderer` uses `std::vector`/`std::set` members (line 282),
  so the TU doesn't compile. Pre-declaring `operator delete` without `throw()` or including `<new.h>` first
  changes nothing. Only the shared fix in the quirks doc (keep DmaVideo.hpp out of gbh_graphics.hpp) is left.
- `SpriteList::CleanupSpriteList_5A7080` (20): 9.6f 0x4BF070 has the same A / keep / B block order (VC7 even hoists
  the shared `push %esi` of the two DeAllocate calls). 13 shapes all leave the keep block as the fall-through
  into the loop test: both `continue` forms with B after the if/else, `goto head_unlink` with the label after
  `continue`, `for (;;)` + `break`, `if (pIter) while`, `if (!pIter) return` at the end of the body, inverted
  outer/inner conditions (44-58), B-with-continue before A (44).
- `ExplosionPool::FreeLowestPriority_543690` (12): the two `lea` temps are swapped (orig in-loop `edx`, final `eax`); 9.6f lays the
  final tail first, so the original may have allocated it first. `goto found` with the label after the final
  store (12), `Explosion* pW` locals in either tail (12), swapped `smallestVal`/`_idx` stores (16), swapped
  declarations (16).
- `PlyDat::SavePlySlotDat_56BA60` (4): 9.6f 0x4A89E0 also has `mov $3,%ebp` before the `len` store,
  so the counter init precedes `len = 126` in the original IL. `s32 k = 0` declared before the memcpy with
  `for (; k < 3; k++)` or `while (k < 3)` (4: the count-down init still goes to the preheader), `k = 0, len = 126`
  in the for-init (4), pDst before the memcpy (80), a `StageStats*` walk (34), count-down with `3 - k` (190).
- `KeyboardLayout::GetLayout_4D6000` (4), `MenuItem::SelectPrevHorizontalIdx_4B6390` (4): reviewed only, the
  earlier notes cover every spelling tried.
- `SetGamma_5D9910`, `TextureCache::ReadTextures_5B92E0`, `ErrorLog::ErrorLog` (0x4D94E0): maintainer
  decisions (crashing `Write_4D9620` call, standalone guard, real `ofstream` member), not retried.

## CarAI / map_0x370 / PathFinder / Draw pass (Oct 6, 9.6f first)
Scores are `quick_score.sh` lines (10.5) / `permuter_score.py --96f` lines (VC7 vs 9.6f).
- **Matched** `CarAI::CheckRoadAhead_448770` (38 -> 0) and `DrawFigure_5D7EC0` (430 -> 0), see their comments and the
  commit messages. For `CheckRoadAhead_448770` the 9.6f shape (globals compared directly, the `== 3` gtx helper) did not
  change the 10.5 score; the last 38 lines were the zero register's start, fixed by an else-if tail with an
  explicit `!pBlock_____` arm. For `DrawFigure` the 9.6f shape (`Fix16 v12; v12 = ...`, `Fix16(u8)`, one
  equality condition) gave 9.6f 312 -> 42 but 10.5 382 -> 540: the two extra statements grew the front-end
  size and pushed `RotateByAngle`'s nested operators the other way. `inlsim.py --scan` found the size range
  with the original's x16/x8/x3 out-of-line counts; the distribution (`Negate_4086A0` inline only in the
  second rotation) then needed +2 size units, which `u32 flags` (as in DrawTexture) gives.
- `DrawTexture_5D8470` (78 -> 8 / 12): `((x_pos + point.x).ToFloat())` on all eight vertex conversions (one
  x87 no-op node each, regsearch had said 2 extra nodes per window) and `verts[3].z` stored right after
  `verts[3].y`. Left: one window where ours issues vertex 2's `fmuls`/`fstps` two integer instructions early;
  regsearch's best is now 4 at the stock limit (so not a window break), and extra parens on vertex 1/2's lines
  (`(((..)))`, `((a + (b)))`, `(f32)`) are 20-53.
- `PathFinder::AddGridCell_554710` (42 -> 8 / 44): `++field_8_pNode` before `++field_C_node_count`
  gives the original's late `push ebp` (ebp then lives only in the distance branch); `v7 = dy² + dx²; v7 *= v12;`
  as two statements keeps the product in the sum's register. Left: the original loads the x difference first
  (edi) and the y difference second (esi); both VC6 and VC7 compute the y term first for every sum order, cast,
  temp type (u16/s32/s16/u8 temps for dx/dy change the whole function's allocation, 76-228) and `Sq()` helper
  tried. A `u16 dx` temp alone flips the order but mirrors the copy/in-place squaring (14).
- `PathFinder::ComputePath_554AB0` (8 / 136): the first `abs < 1` branch in the original's order (`field_1B`
  store, then `new_z` load) and the else branch in 9.6f's order (`field_1B = idx2` first) both swap the roles
  of eax/edx for `new_z` and the switch index (82-90) whatever the declaration order/type of `new_z` or `t`
  (also `cur_z` assigned directly, 26). The 9.6f shape is exactly that order, so the register choice is the
  remaining puzzle.
- `PathFinder::FindNearbyTileMatchingSlopeType_5552B0` (54 / 158): the call sequence matches 9.6f 0x49D7A0 one
  for one; the 9.6f diff is a zero register for the five `= 0` stores. 10.5: the loop's bottom `jne top` must
  fall into the shared `return 0` epilogue with the `return 1` block last. `if (!node_count) return 1; do {...}
  while (node_count); return 0;` puts the `return 0` right but then the entry test gets its own `return 1`
  epilogue copy (82).
- `CarAI::ReactToNearbyCar_451980` (96 / 503): 9.6f 0x431770 shows `v27 = v21 + kAng180` (this = v21), which
  gives the original's 16-bit `add %bp,%di` form (106, the diff then is only v21 in `bp` with `field_0_car`
  spilled vs ours the reverse), two `Ang16` locals initialised from `kAng0_677CE8` at the top (dead stores VC6
  drops) and no default `Ang16` ctors in the turn block (ours has two). `Ang16 v21; v21 = atan2(..)` copies the
  result out like the original but v21 still goes to a slot; `= kAng0` initialisers (in place or at the top)
  move cBC to edi (106-140); a `Car* pCar` local for the switch and turn calls, `CarManager* p60`, `v21 += 180`
  in place, `v26/v27 = kAng0` inits: 96-150. The real `MaxAbsDistance_42A6B0` is 281 (budget), `RawY` stays.
- `CarAI::FollowRoadDirection_44A1F0` (122): the two `SetGoStraight` tail copies are at `if (v3 > (v2 + kAng4_677CE2))` (dropped
  in the original, `jmp`) and `if (v3 < (v2 - kAng4_677CE2))` (kept). Flipping either if/else so SetGoStraight is
  the else arm: 176-196.
- `Map_0x370::CloneColumnWithoutBlock_4E8370` (104 / 108): the three `height - offset` loop bounds load the offset first in the
  original (and in 9.6f), ours the height; the matched `CloneColumnExtendedToZ_4E8220` has both orders for the
  same expression, so it is allocation context. Casts (u32/u16/int/char), `(u8*)` indexing, `i + offset < height`:
  104-818. `do_drop` is `mov al; test al` in the original, `cmpb $0` in ours.
- `Map_0x370::ClassifyArrowOnSlope_4E6190`: the original computes `a5 - 3` in cases 3/4 and jumps *back* into case 2/1's inner
  switch (`je` past the `dec`), i.e. the earlier copies are kept; VC6 keeps the later ones for every outer
  order we can write. Not retried.
- `CarAI::ScanAheadForObstacles_452060` (32): slot offsets only. The original's frame (0x1C) has the cosine temporary at 0x0 and
  `v7`/`new_z`/`v1` at 0x4/0x8/0xC; ours has the three locals at 0x0/0x4/0x8 and the temporary at 0xC.
  `decl_shuffle.py` cannot run on it (interleaved declarations). `Fix16 v7;` at the top or outside its block
  (126), `v7` assigned after its declaration, `new_z` or `v9`/`v10` declared at the top: 32. `v85` and `zpos_`
  are live later, so they cannot be dropped.
  Slot rule (Oct 7, `Scripts/regalloc/slotlog.py`): our list is v82 (size 2), new_z (4 refs), v85 (3), v7 (2),
  then the `$T`s. v82 opens slot 0 and v7 shares it (disjoint blocks); new_z, v85 get slots 1, 2; the cosine
  temporary gets a later one. That's our layout exactly. The original (temp 0x0, v7 0x4, new_z 0x8, v85 0xC) needs
  v7 ahead of new_z in the list (more memory references than new_z, or new_z fewer), v7 not sharing slot 0 (its
  scope overlapping v82's, e.g. v82 declared at function scope), and the cosine temporary sharing slot 0.
### Mid-list pass (Oct 6, Fable worker)
Scores are `quick_score.sh` lines.
- Matched `gtx_0x106C::BuildCarInfoContainer_5AA9A0`: `u32 door_len = doors * sizeof(door_info) + 1;` added to
  `off` at both the total and the pointer advance. One expression folds into a single lea; two uses of
  `off + door_len` keep the original's lea / add / add and the `this` register (the earlier u16 cast is gone).
- Matched `sound_obj::sound_obj` (0x419CD0): `field_1468_v1 = Fix16(0)` (the Fix16(s32) constructor) for the three
  Fix16 fields. `operator=(s32)` returns `*this`, and that reference chained the four stores in the scheduler,
  so `mov %esi,%ecx` for GenerateIntegerRandomNumberTable_41BA90 landed after three of them. `sched.sh` shows the
  chain (each store's successors include the next); with the constructor the stores are independent.
- `Fix16_Point::NormalizeSafe_442AD0` (52): slot map of the original: first GetLength temps yy/Add/xx at
  0xC/0x10/0x14, and the if-branch reuses them (sqrt temp 0xC, the 128 const 0x10, second yy 0x14, Add 0x18, xx
  0x1C, `scaled` 0x20). Ours never overlaps the two expansions' temps (0x10..0x18 and 0x1C..0x24, frame +8). The
  `length = scaled.GetLength()` reassignment is right (the original copies the sqrt temp into slot 8 before the
  divide). Tried: named `xx`/`yy`/`sum` locals inside either inline (52-182), a `length2` local (86: it takes
  slot 8), `s32 scale = 128` (58), a static inline for the scaled branch (127), early return (86), plain
  `GetLength_41E260` (124: budget gives Abs(x) and x*x inline, y*y out of line, the reverse of the original),
  permuter 1500 (best 40, noise).
  Solved (Oct 9, header change not applied, see the report): the slots come from a per-block liveness pass
  (C2 `0x10743C22`), not from scopes. A `$T` whose first reference is a `lea` passed to a call that may throw
  (under `/GX`) counts as used before it is defined, so it is live from the function entry. In ours the
  second expansion's temporaries (the return slot and the `SquareRoot_436A70` argument chain) are therefore
  live across the first expansion and can't share with it. Declaring
  `SquareRoot_436A70(Fix16& a2) throw();` in `fix16.hpp` (as `Add_408660`/`Multiply_408680`/`Negate_4086A0`
  already are) gives exactly the original's slots: score 0 with the current .cpp. Compiling every TU that
  references it (CarPhysics, Hud, Particle_4C, Weapon, char, fix16) with and without the change gives
  identical code, so only 442AD0 changes. Not fixable from the .cpp: the call stays may-throw through a
  `throw()` inline wrapper, a `throw()` function pointer cast (extra temporaries), or the inline
  `Fix16::SquareRoot` (it gets inlined, and an out-of-line call to an inline is still may-throw). The
  `/GX`-off and out-of-line-dtor probes give full or partial sharing, which is how the cause was found.
- `DrawPlayerStatsHelper_5D61A0` (10): 9.6f (0x4C9B40) does `and $0xFF,%eax; mov %eax,%ebp` after the width
  getter and a signed `/2`, so width is an `s32` from a `u8`. With `s32 width` VC6 gives ebp to width and ebx
  to base_xpos and loads the byte through ecx (32); `s16`/`s8` keep the registers but convert in two steps
  (10/12); `u8`/`u16` spill or `shr` (58-60). `const s32&`, `register`, a static inline s32 getter, `& 0xFF`,
  a `half_width` local, `base_xpos -= width`, a `sprite_num` local, `const` param: all 32.
- `AmbulanceTask::UpdateState_4FB330` (2): with `HandleObjectiveState` once after the switch and `return` in
  the ClearTask paths and the case 3 else arm, the layout is byte for byte the original's except that the
  conditional jumps to the join / exit go to the end (18): ours lays out [join][inc arm][exit], the original
  [inc arm][join][exit] (the inc arm ends in `jmp exit`, so dupB's first loop moves join+exit into default's
  `jmp join`). All 24 case orders, inverted case 3 condition (50), and every break/return mix of the
  per-case HOS form (2-18) leave the inc arm after the join.
- `sound_obj::HandleTrainStationSound_414710` (6): `if (!pTrainStation) { store; return; }` early return inlines the store
  block after the test (26); `&&` for the two checks, early returns inside the success path, success path
  `return` + store after the if: 6.
- `sound_obj::ProcessPoliceRadioWordsPlayback_427220` (4): the original has a 4-byte local (`push %ecx`) that
  holds `field_552C[cur]` and 9.6f has none. `const s32`, `const s32&`, `old = old`, `*(s32*)&`, `if (old !=
  old)`: store dropped (40). `volatile u32`: 4.
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180`: `find_96f_counterparts.py` finds no convincing 9.6f pair (best
  0.5 on a 139-byte function), so no 9.6f shape to follow.
## CarPhysics / big-WIP pass (Oct 6, 9.6f-guided)
Scores are `quick_score.sh` lines. Matched: `ApplyImpactForcesAndDamage_55FA60` (179 -> 0), `ComputeCollisionImpulse_55F3B0`
(68 -> 0), `ProcessGroundCollisionAndSurfaceType_55B970` (210 -> 0); see their commits and the new quirks entries.
- `Garage::ParkCarAtDoor_534700` (116): 9.6f 0x489BC0 confirms the shape (one `w` value stored to two locals,
  `Fix16(char)` ctors, `SetXY_432860` storing x then y, `Fix16(y) - (d + w1)` for the double door) and has an
  aligned 0x134 frame (one hidden-return slot per out-of-line operator). Left: the case bodies compute y, then x
  with the constant loaded into the x register (`mov k,%ebx; lea (%ecx,%ebx),%edi; ...; add %edx,%ebx`), ours
  interleaves them with ebx/edi swapped, and the prologue pushes `&field_38` before the inlined
  IsLongerThanOneBlock compare. A block scope around y/z/w1/w2/switch, `field_44 = 0` first, `255 == field_3E`,
  a `bool bLong = field_40` local: 116-120 each and combined. Permuter 730: 70, only with regrouped sums
  (`w1 + Fix16(y) + k`, `Fix16(y) + (k + w1)`) that fix the prologue as a side effect; not applied.
- `PedGroup::GroupAttackPed_4C9B60` (104): 9.6f 0x404EF0 has the same first loop as 10.5 (the list pointer
  spilled to pPed's slot, `i` homed at 0x10, pPed in edi) so it is register priority, not a source form: ours
  gives the strength-reduced pointer edi and reloads pPed. The second loop already matches (pOther/pTarget take the
  registers). `pOther = pPed->field_164_ped_group` before the test (126/132, pPed then lives in eax only),
  `field_30 = 1` before the branch (122). Permuter 1500: 78 only by re-reading `field_4_ped_list[i]` for the first
  GetPanicking (changes the `test k,%eax` into `testl k,mem`; rejected).
- `NetPlay::ReceiveGameMessage_521890` (168): the original reloads pOut/pPlayerIdx from their slots in the loop and
  keeps the `timeGetTime` import in edi for the two calls at the loop end (`mov __imp__,%edi; call *%edi` twice);
  ours hoists the two parameters into ebp/edi and calls through memory. Our build does CSE the import when a
  register is free (`NetPlay 0x51ED00`), so again register priority. Permuter 650: 130, only by deleting the
  `ResolvePlayerInput_521820` call (rejected).
- `Object::HandleSpriteZCollision_5238B0` (146): the `field_50 == 1` arm. 9.6f 0x4843A0 lays the slope path's
  `cmp $1; je` out to the non-slope `*a5 = 1; z = 0; speed = 0` block (VC7 merged the identical blocks) and the
  `!= 1` arm (`cmp $4`, default) right before the final CheckSpriteMovementRegion. In 10.5 the then-arm is a
  separate inline copy that stores `*a5` from `al` (eax == 1 after the compare), which keeps it from merging with
  the non-slope copy; ours merges the two copies (22 bytes + jmp, over the 20-byte merge limit) and so inverts
  the branch. `switch (field_50)` in three case orders (164), `s32`/`u8 v15` locals for field_50 (146/148),
  `*a5 = field_8->field_50` (168: `mov %cl,%dl; mov %dl,(%eax)` and only the tail merges), `*a5 = true` (146).
- `CarThreadTriggers::CheckThreadTrigger_5C8780` (84): reviewed only (see the earlier entries): ours loads pSprite into eax before the
  `jmpl` (and `lea -1(%eax)` instead of `dec`), case 3's car branch is tail-merged into case 5 and its
  GetBasePointer argument is one push after a ternary where the original pushes in each arm.
### Mid-list pass 2 (Oct 6, Fable worker: sound_obj / Ped / Police_38 WIPs)
Scores are `quick_score.sh` lines. No new matches; each target stopped at one of the mechanisms below.
- **Duplicate whole blocks: VC6 keeps the later copy, the original keeps the earlier one.**
  `Ped::AttackTargetStateMachine_46D460` (46) and `PoliceCrew::State5_PursueOrChase_572920` (275) both have
  two identical blocks (`b11 = false; ret` in the inner `else` and the else-if's `else`; the
  `SetObjective2(0,9999); SetObjective(0,9999); break` pair in the kill_char `status == 2` test and in
  `case dead_patient_28`). The original lays the block out at the *first* site, as the fall-through of its test,
  and the second site jumps backward into it (`jmp 0x4BA`, `je 0x5e9`). Ours keeps the second site and the
  first jumps forward. Probes (switch cases in/out of a loop, nested if/else, `break` inside or after the
  if, member calls on a global) always make VC6 keep the later copy; a `goto` to a label in the first block
  makes VC6 float the labelled block to the second site anyway (same code). Negating either `state != 15`
  test, an early-return form, or an inner `if (dist >= half) ... else if ...` chain change far more (66-376).
  In 9.6f (VC7, 0x4ac580) chase_char_in_car_52's else-pair jumps *forward* into the kill_char pair, so the kill_char
  block is a merge target there too. Unexplained; the only probe where the earlier block survived was a later
  duplicate that is a whole `case` body entered straight from the jump table (p2 in the scratch probes).
- `State5_PursueOrChase_572920`: besides the pair placement, the original inlines the first nested
  `Negate` of `MaxAbsDistance` (`neg %eax`) and calls the second and `Max_44E540`, frame 0x20 instead of our
  0x24. `inlsim.py --scan`: caller size +144..+300 gives exactly that; padding the function with 80 `(void)0;`
  confirms it (everything but the pair block then matches). So the original source has about 150-300 more
  front-end size units than ours while compiling to the same VC7 code (9.6f score 73, only the pair block and
  a 1-byte shift differ). Not found: a `switch` on `GetObjectiveStatus()` for the 1/2 tests swaps ebx/ebp.
- `sound_obj::HandleCarTireScrubSound_418720` (4): after `GetCarLinearSpeed_43A240` the original keeps the
  returned pointer in ecx, loads `gCarInfo_48->field_28_max_speed` (cltd) and only then derefs `(%ecx)`; ours
  derefs first. `speed = call(); speed /= max`, `speed = speed / max`, `(speed / max)` in the Round argument,
  `speed *= ...` as a statement: all 4. `Fix16 speed = call()` (NRVO) reads the stack slot (8); `call() / max`
  in one expression evaluates `&max` before the call and keeps it in a register (114).
- `sound_obj::Type_10_HandleCarSkidSound_418940` (108): whole function identical up to register roles: the
  original has a2 in esi, pPhysics in ebx, the first-division temp in edi and `push edi` after the switch;
  ours a2 in ebx, pPhysics in edi and `lea esi,[ecx+0x28]` (the address of `max_speed` CSE'd across the
  GetCarLinearSpeed call; the original reloads `gCarInfo_48`). 9.6f (0x414bc0, paired with
  `add_96f_target.py 418940=414bc0`) shows getters for field_9C/AC/84/88, `Fix16(6000) * (speed / max)` and
  `Fix16(6000) * max(front, rear)` written in each branch with the multiply tail-merged; that shape in VC6
  moves the stack slots (148). `Fix16 speed = call(); speed / max` variants: 122 (reads the local).
- `sound_obj::ProcessOtherObjects_41F520` (4): only case 13/14's `max_distance`/`calc_distance` store order.
  The TODO in the source was wrong: with the original order both full blocks still exist; what changes is
  the cross-jump pairing. The original has fire -> case 4/12 at its `movb 0x32` (7 instructions shared) and
  rocket -> case 13/14 at `movb 1,0x13(%esp)`; ours sends fire to 13/14's `xor bl,bl` (6 shared). Disabling
  rocket's merge (different release_mod) still sends fire to 13/14, so VC6 here picks the *last* identical
  block regardless of match length; swapping the two cases in the source swaps the layout (4 again). Dword
  stores moved after the inner switch (with gotos), `default:` placement, `Fix16(7)`/`.mValue` spellings:
  no effect (28-199). Permuter 500: 4 (the case swap).
- `Ped::GotoAreaByAnyMeans_469060` (30): 9.6f (0x43c480) calls `get_cam_y`/`get_cam_x` on
  `field_14C_internal_target_ped` for the kill_char `MaxAbsDistance`, and with the getters that site matches
  (the original computes dy first). But the two getter temporaries flip the whole register allocation: the
  zero register moves from ebx to ebp, `mov $4,%dl` for the b2 bit test disappears and gDistanceToTarget /
  kFpFour are no longer kept in ebp/edi (348). `Ped* pTarget` local, getters on `this` too, `Fix16(...)`
  copies instead of getters: 348-352; a getter for only x or only y: 836-890. The two remaining
  `cmp %bl,%al` (ours `test %al,%al`) after `FindNearbyTileMatchingSlopeType_5552B0` are not the return
  type (`u8` instead of `bool` changes nothing); 9.6f also uses `test`.
- `Ped::HandlePedHitByObject_45D000` (137): the one real diff is the first `IsRespectNegativeForPlayer`
  site in the inlined `IsPedAThreat_Inline_465D00`: the original spills `field_2E_player_idx` through
  `[esp+0x20]` (the `flag` slot) at both sites. A `u8 player_idx` local at the first site too gives both
  spills, but then the two sites get each other's register pattern (`edx/al` vs `eax/cl`, gang pointer
  loaded before or after the push) and `MaxAbsDistance_4614E0(...) <= kFpOne` puts the result in ecx instead of eax, a
  1-byte encoding difference that shifts every later jump (203). `pMyGang->` at one site (237), `!= 0` / `!`
  spellings (203), a `Fix16 dist` local for the compare reads the slot (139), getters for `this` coords
  (179), permuter 400 (171, an s8 cast and an extern switch: noise).
- `sound_obj::ProcessActiveQueues_41AB80` (131): all register choice around three `gSampManager` calls:
  the original uses eax for the `u8 j` reload (`and eax,0xFF`, 1 byte shorter) and loads `ecx = gSampManager`
  before the `and`; ours uses ecx/edx and loads ecx after the push. The first divergence is
  `mov edx,[esi+0x20]` (ours eax) right after the two argument `Fix16(s32)` constructor calls of
  `AdjustPlaybackRate_41A580`. Permuter 400: 118 (noise).

## Car / CarAI big-WIP pass (Oct 6, agent/big2)

Scores are `quick_score.sh` lines (WIP_IMPLEMENTED emptied).
- `CarAI::DetectCarAhead_44D1D0` 150 -> 16 (not committed: goto variant kept out of the branch, see agent/big2 a459f4bf): both probe switches leave through `goto tail_N;` instead of `break`,
  which makes VC6 keep the north copy of the merged second-probe tail like the original (see matching_quirks,
  "Which copy survives can also depend on how the cases leave the switch"). Left: the final block has
  `arrow_idx + 1` in `al` and `arrow_count - 1` in `cl`, ours the reverse (same instructions, `jbe`/`jae`
  flipped). Tried: both declaration orders, `next > last` / `last < next`, the compare on `field_2F` itself,
  ternaries, `arrow_idx++; arrow_count--` in place (with and without `u8` casts), expressions instead of
  locals: all 16-96, `al` always goes to `arrow_count - 1`. `default:` first in the switch (150), a range check
  instead of `default: return;` (284). Permuter 1000: 12 only by moving the `field_2F = next_idx` store after the
  if (behaviour change).
- `CarThreadTriggers::CheckThreadTrigger_5C8780` (84): 9.6f 0x4C4FE0 calls `AsCar_40FEB0` in every car case (10.5 folds the type check
  when no store sits between the compare and the inline, as in case 2), so `pSprite->AsCar_40FEB0()` replaces
  `field_8_car_bc_ptr` without changing the code. Case 3's car path as if/else with two `GetBasePointer` calls
  (the original pushes in each arm) plus case 7 written out in full: 96, and with case 5 reading
  `((Car_18_Cmd*)pEntry->field_0_pScriptCmd)->field_8_idx` directly (no `pCmd` local, which changes its registers
  so it no longer merges into case 3's else arm): 104 where everything matches except that case 7's body is not
  merged into case 6's (see matching_quirks). The fallthrough form (current source) hoists the pSprite load above
  the `jmpl` whatever the case 6 test looks like (`!= ped` first 84, a `switch` on the type 78 with a different
  jump table, `goto` into case 6's body 75 but AsCharB4 no longer folds). Not committed (84 vs 104, different
  remaining problems).
- `CarAI::ReactToNearbyCar_451980` (96): the whole diff is one spill choice: the original copies the atan2
  result into `bp` (`v21`) and spills the `field_0_car` CSE to 0x14(%esp), ours keeps `field_0_car` in `ebp` and
  `v21` in memory. `Ang16 v21; v21 = atan2(...)` copies the result (`mov (%eax),%ax; mov %ax,slot`) but still to
  a slot, `v27 = v21 + kAng180` gives the original's `add %bp,%di` form (106 with the spill still wrong). No
  effect: `v21`/`v26`/`v27` declared at function scope, a `Car* pCar = field_0_car` local after `v21` used
  for the switch, the turn calls or both (96-106), before the atan2 (180), `v27.rValue = v21.rValue`, an `s16`
  `v21` (178), `v26`/`v27` initialised then overwritten (216). Permuter 1200: 82 only by inverting the final
  `v26 < v27` (equivalent) plus a cached switch index; the spill is the same.
- `CarAI::FollowRoadDirection_44A1F0` (122): the two `SetGoStraight(); return;` tails. `return;` inside either or both arms
  (122), SetGoStraight as the fall-through of an inverted test (180), `goto ret_n1;` to a label on the case's
  `return` from one or both sites (122), the outer `v12 <= A` branch pair swapped (210, changes the layout).
- `TrafficSpawner::SpawnTrafficCar_582480` (8): identical case 1/2 bodies (notes above) keep case 2's -1 block; `goto`
  instead of `break` in the a2 switch: still 8.
- `CarManager::SpawnCarOnRoadNetwork_4458B0` (469, skeleton 0): the corner switch's down_2 -> up_1 merge is already
  the original's; what is left is register permutation from the start (`dir` in edi vs esi, junction index in
  bx vs di, FindArrowBlockInJunction's pushes) and the dead-parameter-slot frame. A `goto` out of the corner
  switch: 482.
- Not attempted this pass: `HandleCarHitByObject_43F130` (882), `ManageTrafficCarDirection_448CE0` (1897),
  `UpdateCollisionBurst_state_31_34_53BAC0` (463), `EmitBloodBurst_53E450` (325), `Object::
  IntegrateHorizontalMovementAndCollisions_524630` (584), `DMA_Video_LoadDll_5EB970` (1034).
### Far-list pass (Oct 6, Fable worker: map_0x370 / Frontend / TrafficLights / PublicTransport / Ped WIPs)
Scores are `quick_score.sh` lines (10.5) and `--96f` lines (9.6f, VC7). Baseline 3294, one improvement, no new match.
- `Map_0x370::CloneColumnWithoutBlock_4E8370` 104 -> 8 (committed). Two source changes, both confirmed with VC7 against 9.6f
  0x463C30 (108 -> 12), so they are shape, not a VC6 quirk:
  - `new_idx` assigned in both `do_drop` branches (VC6 hoists the load/store/`lea` above the `je`). Assigned
    once before the `if`, the `do_drop` test is a `cmpb $0,0x20(%esp)` scheduled before the `new_idx` store
    (eax is live, so no `mov al; test al`).
  - The copied height read through `const u8& new_height = pColumn->field_0_height` at the four
    `pNew->field_0_height = ... - 1` sites and the plain copy. With `pColumn->field_0_height` directly, every
    `pNew->field_0_height - pNew->field_1_offset` loop bound in that branch loads height first (`mov (%edx),%bl;
    mov 1(%edx),%al; sub %eax,%ebx`), the original offset first with the result in the other register. Any
    `const T&` local in scope toggles it (`const s32& new_idx = field_360_column_words` (a conversion
    temporary), `const s32& height`, `const u8& offset`, `const gmp_col_info& col = *pColumn`), but the
    toggle is scoped: a function-scope one also flips the in-place loop at the end, which must stay. Two of
    them cancel. Casts, `i + offset < height`, `bound > i`, inline getters, a `Len()` inline: no effect.
  - Left: the original has the hoisted `mov 0x360(%ecx),%eax; mov %eax,0x1C(%esp); lea` *before*
    `mov 0x20(%esp),%al; test %al,%al; je`, ours after. `pNew` computed before the `if (do_drop)` gives that
    order but swaps eax/ecx for `column_idx`/`this` at the top (the `this` spill moves to the first
    instruction) and `offset`/`new_idx` swap their dead-parameter slots, 320-330, in VC6 and VC7 alike; no
    toggle, `else`-wrapping of the in-place branch, `u16** pColumns` local, `s32`/`bool` `do_drop`, `!= 0`,
    swapped branches or a `bDrop` copy changes that. The permuter (3 runs, 4000 compiles) only "fixed" the top
    by moving E's zero store or the `field_1_offset` copies before the loops (wrong), and its 44 was the
    `const s32&` conversion temporary.
- `Map_0x370::AdvanceAlongRailway_4E6660` (4): `pPrev = pBlock` after `SnapZToRailway_4E65A0(x, y, &z, 1, 1)` is 48 with every
  `(s32|bool|u8|char_type)` pair for the two parameters; VC6 keeps the 1 in ebx for both pushes whenever ebx
  is free across the call. Assigned at the top of the else block (64) or after `dist +=` (82).
- `Map_0x370::ClassifyArrowOnSlope_4E6190` (60): cases 3/4 as `switch (a5 - 2)` with cases 1/2, `rel = a5 - 2` or `a5 -= 2`
  before the inner switch: 116 (the cross-jump into case 1/2 still goes the other way).
- `Map_0x370::IsProbePathClear_4E5640` (233): all 13 locals declared at the top (233 unchanged), then 400 random
  declaration orders (own shuffler, `decl_shuffle.py` stops at the `Fix16_Point pos_diff(...)` line): not one
  changes the score. `Fix16_Point pos_diff; pos_diff.x = ...` 329. The slot layout (pos_diff 0x10/0x14 in the
  original, 0x18/0x1C ours; `i`, `value_1.ToInt()` and the z temporaries in other dead parameter slots) does
  not come from declaration order.
- `Frontend::ChangeMenuPage_4B3170` (353, structure 46): same experiment, 20 declarations at the top
  (`saved_main`, `pPage`, `playerSlotSetting`, `best_opponent`, `user_value`, `time` moved up), 400 orders: 353
  throughout. `u16`/`s32 playerSlotSetting`, `(u8)`/`(char_type)` casts on the `SetPlySlotIdx` argument: 353
  (the original's `mov %al,%cl; push %ecx` vs our `push %eax` is not the type). Left besides slots: the
  frags/points/times loops rotate ebx/ebp/edi (`best_opponent` in edi in the original, ebp + a spill ours),
  frame 0x108 vs 0x100, `setne %dl` vs `%cl`.
- `Ped::IsThreatToSearchingPed_4661F0` (418, skeleton 4): 9.6f 0x437670 default-constructs three `Fix16`
  locals at the top (frame 0x50 vs our 0x40 fits them plus a `player_idx` byte at 0x2C, which the original
  stores and reloads at the *first* `IsRespectNegativeForPlayer` site). Separately: `u8 mode` switch copy 418,
  `Fix16 candX/candY/dist` at function scope 438, `u8 player_idx` at the first site 446. Prologue: original
  `xor eax,eax; mov al,gTargetSearchMode` before `push ebx`, ours `mov eax,...; and $0xFF` before `sub esp`.
- `TrafficLight::Init_5C1D00` (738): the original keeps `gMap_0x370_6F6268` in esi, x in ebx and `y`
  (`and $0xFF`) in edi from the prologue and spills `this` to 0x14. A `Map_0x370* pMap` local: 800,
  `+ Object_5C* pObj`: 1052, `s32` copies of x/y: 800.
- `Frontend::SetupMenuStringsOptionsElements_4B0220` (254), `PublicTransport::SpawnTrainsFromStations_578860`
  (601, frame 0x68 vs 0x58), `Ped::UpdateMovementTowardsTarget_4672E0` (560), `CarDoorAlignmentSolver_545AF0`
  (875), `Map_0x370::IsMoveOntoSlopeTileBlocked_4E0130` (548), `Map_0x370::AdvanceAlongRailwayChecked_4E7190` (218, structure 6; `tmp`
  declared first/before `last_x`, `last_*` declared then assigned: 218): scored only.

## MapRenderer / rest pass (Oct 6, worktree agent/rest)
Scores are `quick_score.sh` lines.
- `MapRenderer::ProjectVert_4EB940` 4 -> 0 (**MATCH**). The last diff was `pop %ebx` before `fmuls 8(%ecx)` in the
  epilogue. `sched.sh` showed the y line's x87 chain in the final window: the two paren no-ops *before* `fmulp`
  gave the pops free cycles ahead of `fmul [ecx+8]`. One no-op *after* `fmulp` instead (parenthesised product
  `(A * B) * (pVert->z)`) blocks the last `pop` for one cycle, so `fmuls` is issued first. 256 forms of the two
  conversions (0-4 parens, f32 local or not) alone never moved it: the position of the no-op matters, not the count.
- `DrawGradientSlopeSouthwards_4F1660` 8 -> 4 and `Eastwards_4F33B0` 16 -> 8 with `VertProjector3`'s y line as
  `Rounded2(ypos) * P3(field_60) * (pVert->z)` (`P3` = `(((v.mValue / 16384.0f)))`, no f32 local). Left in both (one
  site in S, two in E): `fmuls k` of `field_60` is issued *before* `idiv` (cycle 153 vs 154); the original has it
  after. With an f32-local store no-op before that `fmul` (the `Rounded*` forms) the no-op waits until the idiv
  completes (cycle 176) and the `fmul` follows at 177, but then the `lea` of the `Add_408660` return slot (ready
  since the idiv) takes the two-cycle gap before `fildl gYCoord` (the original has it after). Both `fmul -> nop`
  edges carry the fmul's latency 3 and `fmul -> fild` is 0, so the original must have no node between `fmuls k`
  and `fildl gYCoord`; any unparenthesised `f / 16384.0f` is then reassociated (constant hoisted past `fmulp`:
  `fmulp; fmuls z; fmuls k`), so the shape is not found. Swept ~1500 forms: x and y lines separately over
  {`Rounded`(no paren), `Rounded2/3/4`, `ToFloat()`, `P0..P3` (no local), `(f32)` casts `C1..C5`, f32 store after
  the division} x {`pVert->z`, `(pVert->z)`} x parens around the product / the whole line. `Rounded`/`P0`/`C4`
  forms (no paren) reassociate; `ToFloat()` for ypos makes ypos heavier so it is loaded first. Nothing below 4/8.
- `TagGameHudUpdate_4DADA0` (54): five more structures (bShow at outer scope with if/else; the clear block as the
  else arm with its own ClearPager copy + return (211, no tail merge); `if (!bShow) {clear; return}`; show+return
  inside the then arm): 54-211. The 9.6f copy (0x462530) has the same layout as 10.5 (first-flash block, then
  clear + ClearPager, then the `> 0` block, then show), so the shape is in the source, not in VC6.
- `SetWindowedMode_5D9510` (14): `sched.sh` shows `push $0x316` (p40) losing the two-per-cycle slots at cycles 23-27
  to the eight RECT/global loads (p56-74) that are ready at the GetClientRect call (their call->load edge is 0
  latency); the original issues the push with the `window_height` load, so there its RECT loads are not ready at
  that cycle. `volatile` RECTs (62), the sizes as `s32 w, h` locals (85), both RECTs through `RECT*` locals (16),
  a `UINT flags` local (14): no.
- `Hud_Arrow::UpdateScreenPos_5D0850` (86): the diff is one block: ours reads `field_10_radius_pos` once
  before the first `__alldiv` and keeps it in a stack slot for both the `* 64` and the `/ distance` use (the
  frame is the same size, `distance` moves to another slot); the original reloads it twice (into `ebx` after the
  `imul`, then from the field), and loads `field_60.x` into `eax` for `imul %ecx` where ours does `imull 0x60(%edi)`
  with factor in eax. Removing the second use makes ours load late too, so it is the cross-block CSE of the two
  field reads. `factor * field_60.x`, `Fix16(mValue * 64)`, `mValue << 6`, a `radius64` local before/after
  `factor`, `prod` local, `*=` for the ui scale, `const Fix16&`/`this` pointer locals: 86 or worse (134-146).
- `Char::TurnToFreeAdjacentFace_54C3E0` (58): the paired 9.6f 0x4994D0 is an older version of the logic (face switch over four
  angle globals + 0x491F10), confirmed; `find_96f_counterparts.py` offers nothing else. The original's four
  `lea`/`push` tails rotate registers continuously (edx/eax, ecx/edx, eax/ecx, edx/eax) and only the first and
  last merge; ours allocates all four alike. Not retried.
- `Char::ContinueMovementAfterCollision_54B8F0` 392 -> 220: `volatile char_type bMoved = false` declared after
  the `Jumping_15` early return (its store then follows the compare, the original has it before, but the tail
  layout and a `push edi` move closer). ebx/ebp/edi are still pushed at the top (the original pushes them after
  `mov 0x18(%esi),%eax` in the next block, the late-push quirk); a non-volatile `bMoved` is far worse (524),
  `x_vec`/`y_vec` declaration order and `bMoved` assigned after the return: 220.
- `InputDevices::read_input_device_498DA0` (104): the original's entry stores are `0 -> 0x14` (the slot
  `padItems` later uses) and `1 -> 0x18` (the slot `kbResult` later uses), ours `bReleased = 0` and `padItems = 1`
  in other slots. `DWORD padItems = 0; HRESULT kbResult = 1;` at the top, with `bReleased` uninitialised or
  declared in the loop, and `padResult` hoisted: 134-148, so the slot sharing is VC6's, not the source's.
  **MATCH (Oct 9)**: the slot order is the frame pass list (`Scripts/regalloc/README.md`): all four had 4 refs and
  `bReleased` reached its 4th last, so it needs a 5th ref at frame time that the final code doesn't show.
  Cases 226/227 set `bReleased = 1` directly, the others keep the `bRelease` flag, and after the switch
  `if (bRelease) bReleased = 1;` then `else if (bReleased)` for the release block. FlowOpts (after the frame
  pass) merges the three stores into one. Setting `bReleased` in every case (no flag) fixes the slots too (77)
  but gives 224/225 a store on the release side, so their jcc goes to the pressed block instead.
- `PlayerScoreTracker::AwardPedKilledScore_592660` (77), `GetNextRotationToward_550F60` (164, per-case ax/cx/dx rotation),
  `Draw_4F6A20`, `DrawRightSide_4EAF40` (125), `draw_bottom_4ED290` (123): looked at only.

## Fresh pass (Oct 6): DrawBackground, LoadStringTbl, STORE_CAR_INFO, the Particle/Object/Car big three

Scores are `quick_score.sh` lines. Matched: `Frontend::DrawBackground_4B6E10` (72 -> 0, see the new tail-merge
entry in matching_quirks.md). The 9.6f copy (0x453020) showed the way: it ends with `mov %eax,8(%esp)`, the last
right-hand blit's result stored into the slot that was passed as the second out pointer of
`GetTgaIdxsForMenuScreen_4B6B00`. So the second "tga index" is a dword local (`(BYTE*)&ret`, read as `(u8)ret`)
that also takes that blit result, and a read of it (`if (ret == -10) { }`) follows. VC6 drops the store after
the tail merge, so the two retry blits stay apart; without the read the store is dead early and the tails merge.
Tried before finding it: an `s32` return type with `return blit()` on one side and a discarded call on the other
(24: breaks the merge, but then `blitRet` needs a register), assign-then-return on either side (72), a volatile
store (20), the dword local without the read (72).

- `ScriptManager::LoadStringTbl_5121E0` (52): still the dead `(len + 9) & ~1` in `edi` in the first
  loop and the register/slot swap that goes with it. 9.6f (0x475D30, VC7 /Ob0) has the very same dead `and`, so
  it is in the source and both compilers fail to remove it. VC7 does not inline `__forceinline` under /Ob0
  (checked), so it is not a helper. Spellings that VC6 removes completely: `aligned = len & ~1` with the local in
  or out of the loop, `len &= ~1` after the uses, `(void)`, comma, `switch (x) { default: }`, folded reads after
  the loop (`if (a == 0) {}`, `a != a`, `a - a`, `a == 0 && a != 0`, `+= 0 * a`), a `str_count` reused as scratch,
  `volatile` (50: a store). What VC6 keeps: a dead loop-carried accumulator `x += len & ~1` (56, `and $0xFE,%al;
  add %eax,%edi`) or `p += len & ~1` on a pointer (46): the `and` stays but so does the `add`, and with that
  third loop variable the pointer and total take the original's ecx/edx. The second loop as a rotated `while`
  (the original's `test %ecx,%ecx; jbe` on the zero-extended size) still shifts the registers (94).
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180` 121 -> 102 (committed). The original's `this` for both
  `ReassignAllocatedCarType_443EE0(8)` calls is the value just stored to `gStoredCar` (`mov 8(%ebx),%ecx; ... mov
  %ecx,gStoredCar; ... call` in the inner block, `mov %eax,%ecx` from `pCar` in the else), so both are written
  `gStoredCar_6F7560->Reassign(8)` and VC6 forwards the store; `pParam2->field_8_car->Reassign(8)` reloads. The
  operand order `pCar != gStoredCar` (not `gStoredCar != pCar`) is worth 23 lines on its own. Left, all register
  allocation: `pCar` is loaded into `ecx` (original: `mov 0x16C(%eax),%eax`, reusing `pChar`'s register) and
  `four` is folded into immediates (original `mov $4,%edi`). The permuter's "improvements" (76, 52, 50) are a
  wrong store order in the else branch (it loses the original's reload of `pParam2->field_8_car` after the
  `gStoredCar` store) or deleted statements; they do show that the `pParam2->field_8_car = pCar` store is what
  makes `pCar` outrank `gStoredCar` for `eax`/`ecx`, and that the else-branch reload is what makes VC6 fold
  `four` (with `gStoredCarId = pCar->field_6C` instead, `four` is in `edi` and ebx/esi/edi are the original's).
  No `pChar` local, nested `if`s, hoisted declarations, `four` declared one or two scopes out, `pParam2->field_8_car`
  instead of `pCar` in the compare (forwarded, identical asm): no change. No 9.6f pair.
- `Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0` (463): the diff is stack slots and one allocation
  choice. The original keeps `max_sub_state` in `bl` (`mov $0xC,%bl` at its first use, `cmp %bl,%al`, `mov
  %bl,0x46(%esi)`) and spills `pCar` (stored at entry and at the switch, reloaded from 0x20 for the late
  `else if (pCar)` reads); ours keeps `pCar` in `ebx` throughout and puts `max_sub_state` in a byte slot.
  Removing the late `pCar` reads (diagnostic only) gives `bl` to `max_sub_state`, so it is a weight decision.
  `max_sub_state` declared at the top: 453, but the 12 is then stored to memory at entry. 9.6f copy registered:
  0x490130 (`add_96f_target.py 53BAC0=490130`); it also stores both `pB4` and `pCar` at entry (VC7), and has two
  `Ang16` default ctors at the top (`angle` and one more). Not finished.
- `Object::IntegrateHorizontalMovementAndCollisions_524630` (584) and `Car::HandleCarHitByObject_43F130`
  (882): scored and looked at only; both differ in register assignment from the first block (`this` in edi vs
  ebx, the zero register) and need a rewrite rather than tweaks.
## Near-miss pass (Oct 6, worktree agent/near4)
Scores are `quick_score.sh` lines. One new match.
- `PlyDat::SavePlySlotDat_56BA60` 4 -> 0 (**MATCH**). `sched.sh -r` showed the `len = 126` store and
  the outer counter init `mov $3,%ebp` both at priority 4.0, the store first by IL order because the loop optimiser
  appends the counter init to the preheader. Accumulating `len` in the inner body (`len++; len += 4; len += 4;`,
  the style of the matched `SaveHiScores_56BF20`) makes VC6 fold the induction variable's final value into a store
  emitted after the counter init. `len = 126` after the memcpy / in the loop body (hoisted) / in the for-init /
  before the call / as the declaration initialiser: 4; after the loop or `pDst - this`: 12-18; count-down loops
  and a running `StageStats*` pointer break the pointer strength reduction (12-46).
- `AmbulanceTask::UpdateState_4FB330` (2): scratch-TU experiments show chain-lowered switch bodies are laid out and
  ordered default, 6, 5, 3 whatever the source order, and the exit block always follows the lowest case; tried
  per-case HOS and HOS-after-switch forms with `return`/`break` mixes in the inc arm (`return` inside the `> 500`
  if, both, `<= 500 return`), `case 0/2/4: default:`, no default + tail, dead code after the switch, `for (;;)` and
  `do {} while (0)` wrappers, if/else followed by `break`, then-arm `break` + inc arm after the if: all keep the `jle`
  on the adjacent exit copy. An if/else chain and a jump-table switch give the original's shape (`jle` far, own
  `ret` copy after `movl $5`), but with `cmp`/table dispatch.
- `sound_obj::ProcessOtherObjects_41F520` (4): with the original 13/14 store order the only difference is the fire
  cross-jump target (13/14 at `xor bl,bl`, the original 4/12 at `movb $0x32`). VC6 takes the last identical block:
  making 4/12 identical to fire's whole block (`samp_idx = 189`) still goes to 13/14; making 13/14 differ
  (`release_mod = 16`) goes to 4/12 (2). Fire with volume 85 scores 0 but jumps into the wrong block (verifier blind
  spot, see matching_quirks.md). Label order, inner/outer `default` position and `break` form, fire after the
  explosion case, rocket made different: no change.
- `sound_obj::ProcessPoliceRadioWordsPlayback_427220` (4): the volatile store's barrier edge to the `cmp` is the
  cause (sched log). Non-volatile forms that might survive DSE: `struct {s32 a;}`, `union`, `Fix16.mValue`,
  `memcpy(&old, ...)`, `__asm {}`, `const s32&` to the element, `s32* p = &old; *p = ...`, `volatile s32& r = old`
  (4, same edge), a dead conditional use: all drop the store (40) or keep the edge. A later `*(volatile s32*)&old`
  read keeps a plain store with the compare in the right place but adds the reload (34-36). `u32 cur` local (56),
  compare precomputed in a `u8`/`bool`, comma, `| (old & 0)`: 4.
- `sound_obj::HandleCarTireScrubSound_418720` (4): the `[eax]` load's WAR edges (sched log) force it before the
  divisor's `eax` use. A `Fix16&` inline parameter bound to the call with `/=` inside copies the pointer and loads
  late (right order) but stores back (`mov %eax,(%esi)`, 48); with `/` inside (needs budget padding to stay inline,
  `inl.sh`: nested budget 56 < 57) the dividend is evaluated first (54); `Fix16&`/copy-ctor/NRVO locals read the
  slot (8); `/=` on the temporary itself evaluates `&max` before the call (120).
- `KeyboardLayout::GetLayout_4D6000` (4): sched log: the two KLID byte loads (p46/p38) beat `lea &v2` (p28) at the
  first cycle after the call; `char*` to Buffer, `const char*` to KLID+6, `v2` declared first, `s32*`/`s32&` to v2:
  4; a 4th sscanf argument: 34.
- `MenuItem::SelectPrevHorizontalIdx_4B6390` (4): `BYTE tmp` flag alone or with the sibling's `u16&` (28:
  copies si to di), raw `*(u16*)((u8*)this + 0x6E)` at the top and/or in the condition, `(s16)` compare, `pThis`
  local, reversed `&&`, `volatile bFound` (30): the loop compare still CSEs to `si`.
- `sound_obj::HandleTrainStationSound_414710` (6): `return` in both arms, early `!pDriver` return + then-arm `return` + store after,
  `return` after the if/else, else `return` + outer `return`: 6.
- `DrawGradientSlopeSouthwards_4F1660` (4): `regsearch.py` finds no window limit below the stock score, so it is
  not a window break; not retried after the ~1500-form sweep above. `TrafficSpawner::SpawnTrafficCar_582480` (8): not retried.

### Fresh pass over the near misses (Oct 6, agent/fresh2)
Scores are `quick_score.sh` lines. Variants were compiled in a mirror of `Source/` (symlinks plus the edited
file, so a header could be swapped per variant) without touching `build_vc6/`.
- `ErrorLog::ErrorLog_4D94E0` 32 -> 0 (**MATCH**, 3296 -> 3297). The original constructs the member
  `ofstream` (`??0ofstream@@QAE@XZ`, `push $1` is the virtual-base flag) and registers EH state 0 before
  `Open_4D9470`. The `fake_ofstream` buffer hack hid both; `sizeof(ofstream)` is 0x3C under VC6 (probe:
  `char c[sizeof(ofstream) == 0x3C ? 1 : -1]` compiled with `compile.sh`), so the real member replaces the hack
  for `!defined(__clang__) && _MSC_VER <= 1200` and `field_3C_pLen` stays put.
- `Hud_PauseScreen::DrawPlayerStatsHelper_5D61A0` (10): the role swap of `ebx`/`ebp` (width vs base_xpos) with
  `s32 width` is insensitive to `u8` (58, slot + `edi`), `s32 width;` then assign, the combined
  `get_sprite_width_4C7220` inline, `(s16)` on the getter, `s16 sprite_idx`, a `half` local (76), an explicit
  `Fix16(base_xpos - width / 2)` (62): all 32 except where noted.
- `Weapon::fire_truck_gun_5E0E70` (10): the `pTurret->field_0->field_0` chain through `eax` with
  `lea 8(%esp),%ecx` before the load. `rValue +=` plus `Normalize()` (300, the loop inlines), `Ang16(a + b)`
  ctor (74), no `pTurret` local (20), a `Sprite*` local (26), `gun_ang = word; gun_ang += sprite angle` (228).
  `find_96f_counterparts.py` gives no 9.6f partner (best share 0.38).
- `Particle_4C::UpdateAttachedEmitter_state_9_10_53B670` (12): the Ang16 slot 0x10 vs 0x12. An `s16 rnd`
  local for `get_int(8)` (12; `rnd - 4` folded into it: 16, the `sub` moves above the `movswl`), `angle`
  declared before/after `jitter` at function scope (52), `jitter +=` (54), a `Fix16 half` local (12),
  `operator+=` returning void (12), `Fix16_To_Ang16` through the `(s16, u8)` ctor (12), `angle` built with the
  `const s16&` ctor (12) or the `(s16, u8)` ctor (12). Whatever holds 0x10 in the original is not a visible
  temp of these expressions.
- `ExplosionPool::FreeLowestPriority_543690` (12): the two `lea` temps swapped between the in-loop and final tails.
  `smallestVal_idx = last_idx` before the in-loop store, a `u8 idx` for the final tail, a `Explosion*` local
  in the in-loop tail: all 12.
- `ParticleManager::EmitElectricArcParticle_540320` (20): the rng/word `imul` operand registers. A left-wide
  multiply (`(__int64)a.mValue * b.mValue`) in a static inline, with the `Fix16*` ctor via a `tmp` (20) or via
  `MultiplyLeftWide` (20); the same inside `Ang16(Fix16(...), 0)` directly: 168.
- `SpriteList::CleanupSpriteList_5A7080` (20): VC6 lays the keep block out as the fall-through into the loop
  test whatever the source order: `if (...) { A; continue; } else { K; continue; } B` (20), `goto head_unlink`
  with the label after `continue` (20), `if (!pIter) return` after the unlink branches (28). The matched
  `PruneNonCollidingSprites_5A7240` (`if (keep) K else if (pLast) A else B`) is laid out in source order K, A, B,
  so the original's A, K, B order is still unexplained.
- `PathFinder::FindNearbyTileMatchingSlopeType_5552B0` (54): the `return 0` epilogue placed right after the
  loop's bottom `jne`. Flat `if (Process()) return 0;` chains (54), `if (count) continue; return 0;` (54),
  `for (;;)` with an explicit top `return 1` (54), `if (!count) return 1; do {} while (count); return 0;` (82),
  `goto fail` for the end-of-body `return 0` only or for every in-loop `return 0` with `fail: return 0;` after
  the final `return 1` (54): VC6 ignores the textual position of the shared epilogue here.
- `PoliceCrew::State6_ShutDown_574720` (46): with `u8 i = 0` at the top, writing the three literal-0
  `SetObjective2_463830(0, 9999)` calls as `objectives_enum::no_obj_0` does not remove the `ebp` zero register
  (128), so enum vs literal zeros in pushes is not the missing count.
- `Fix16_Point::NormalizeSafe_442AD0` (52): `Fix16 length; length = GetLength...()` (209) and additionally
  `Fix16_Point scaled;` hoisted (204) are far worse; the slot reuse of the second GetLength result with the
  first expansion's `y*y` (0xC) stays unexplained.
- `Camera::ApplyCarVelocityCameraOffset_436200` (58): `compare_callees_multiset.py` reports a missing
  `ErrorLog::Write_4D9620` call, but mapping every original `call` through the csv shows none (the targets are
  `Multiply/Add_40866x`, `atan2_fixed_405320`, `Abs_436A50`, `SquareRoot_436A70`, `GetLinearVelocity_43A450`,
  `Multiply_438FE0` and the `__all*` helpers), so that report is a tool artefact. 9.6f 0x41EBF0 calls
  `SetFromPolar_41E210` on `offset` by reference and then two `add_40E530`, i.e. our shape. The one dead
  `offset.x` store: `SetFromPolar_41E210` overload (62), the two assignments written out (162), by-value
  `Fix16_Point offset(sin * r, cos * r)` (174).
- `Garage::ParkCarAtDoor_534700` (116) and `PedGroup::GroupAttackPed_4C9B60` (104): re-scored and read;
  nothing new beyond the existing notes (register priority between `pPed` and the list cursor; `w2`/`&field_38`
  swap). `compare_globals.py` flags nothing on any of the targets above.
## sound_obj / winmain / Hud pass (Oct 6, worktree agent/fresh3)
Scores are `quick_score.sh` lines. One new match.
- `sound_obj::Type_10_HandleCarSkidSound_418940` 108 -> 0 (**MATCH**). 9.6f 0x414BC0 paired by hand
  (`add_96f_target.py 418940=414bc0`): getters for field_9C/AC/84/88 (no effect in 10.5), `(speed / max) *
  Fix16(6000)` with the 6000 built first. Steps: the raw 64-bit division expression (108 -> 82: the
  `const Fix16&` divisor is otherwise bound before the call, see matching_quirks), then the permuter's `>= 1`
  showed the register permutation (a2/pPhysics/late temp) could flip (30, but `cmpb $1`), and storing
  `field_20_rate` per branch instead of through `new_rate` gave 0 with `> 0`. No effect: `v4 = call(); v4 /=
  max` / `v4 = v4 / max` (122, divisor evaluated first), `Fix16 rear` locals, cached thresholds alone,
  by-value skid getters, `rate` or the skid locals declared elsewhere, `s32 rate = 16000` without default,
  `Fix16 v4` per branch, no pPhysics local (142).
- `sound_obj::HandleCarDoorSounds_4182E0` 286 -> 138 (not committed: the shape that gets there is wrong). The
  original holds 0 in ebx (flags, `field_3C`/`field_34` stores, `push`, byte compares), pCar in edi,
  `(u32)i` in ebp across the open block (so `displacement` spills to 0x20) and a2 on the stack. Ours has no zero
  register until the close block's release-mod if/else is written through a local or a ternary (138/154); then
  pCar/`(u32)i` have ebp/edi swapped and `displacement` stays in a register. Tried on top: flags before pCar,
  `char_type` flags, `== 0` tests, written-out `IsStartingToOpen/Close`, a shared inline for the 3/5 store
  (286), `mod` at function scope (138), `5` then override (296), `model` read from pCar (198), a `pDoor` local.
  Permuter 1000 + 1000: 118 only with the ternary, `&&`-merged distance/volume tests and a bogus `u8 rate`.
  No 9.6f pair (`show_96f.py`: unpaired).
- `TagGameHudUpdate_4DADA0` (54): `if (cond) { if (!byte) {...} } else { byte = 0; dword = 0; bShow = false; }`
  followed by the `dword > 0` block and `if (bShow)` (the structure the original's layout suggests: the
  not-flashing stores sit between the first-flash block and the `dword` load, with the clear block moved into
  the else arm by dupB) scores 93: VC6 lays the else arm first and hoists `mov $1,%bl` above the tests.
- `Hud_Arrow::UpdateScreenPos_5D0850` (86): the two `field_10_radius_pos` reads are CSE'd into a slot in
  ours, reloaded in the original. A `Fix16 r` local for the second read, the raw `<< 14` division, `Fix16(mValue
  << 6, 0)` for the first: 86; a `radius` local for the first: 146. `frame_slots.py`: the original's `distance`
  is the hidden-return slot of all three GetLength arms (0x10); ours gives each ternary arm its own temp and
  copies into 0x20, which is the `Fix16 d = inline_with_returns()` shape whose budget breaks the projection.
- `Map_0x370::AdvanceAlongRailway_4E6660` (4), `SetWindowedMode_5D9510` (14), `ClassifyArrowOnSlope_4E6190` (60), `PlayerScoreTracker::AwardPedKilledScore_592660`
  (77, the occupation/kill-type switch interleaving): reviewed against the notes only. `ErrorLog::ErrorLog` was
  matched by another worker meanwhile.

## Register-only WIPs (regalloc pass, Oct 7)

`Scripts/regalloc/regonly.py` finds the WIPs that match except for registers: only
`ExplosionPool::FreeLowestPriority_543690` and `Char::UpdateImmobilized_5520A0` (6 lines each). Both are local-temp
round-robin differences (`Scripts/regalloc/README.md`), not colour-pass ones.

- `FreeLowestPriority_543690`: our in-loop tail's `lea` is the first round-robin pick (eax), the final tail's the
  second (cursor at ecx, which holds `this`, so edx). The original needs the final tail generated
  first, or one more round-robin temp in the in-loop tail (the `mov %edi,%eax` copy is a colour-pass
  live range in ours). No change to that order: in-loop `goto` to a block after the final tail,
  the final tail written before the loop with gotos, `if (cv != 1) ... else`, and index spellings
  `(s32)`, `(u32)`, `& 0xFF`, `u8`/`s32` idx locals, `smallestVal_idx = last_idx` inside the index.
  `for (;;)` with the exit test (and final tail) at the top does generate it first and gives the
  right registers, but lays the final tail out first (30 lines).
  Live range kinds (`@R k=`): the two tail copies are optimizer temps (kind 3, ids 0x144 final and
  0x14a in-loop), so (b) would need the optimizer not to create the in-loop one. The 99 constant at
  entry is a colour-pass constant (kind 0x100d); `smallestVal_idx = smallestVal = 99` and the other
  initialiser chains don't change that. A `default:` case with its own copy of the in-loop tail gives
  the final tail eax but leaves an extra copy (not merged).
  Block order (Oct 7, `Scripts/flowopt/sinklog.py`): the in-loop return gets its place from the loop
  sink pass `0x10740251` (index 44 at numbering, final tail 48, so it goes between the latch and the
  final tail, as in the original layout). For the final tail to be generated first, its index would
  have to be lower (written earlier, as in the `for (;;)` variant), and in the pass dump nothing
  after that pass moves the two blocks again. So the original's layout rules out (a). It made one more round-robin pick before
  the in-loop `lea`. The likely candidate is the `mov %edi,%eax` copy as a local temp rather than optimizer
  temp 0x14a. That copy is already in the IL at code selection (boundary `10765b5c`), so what decides it
  is in the optimizer, not the block order. 9.6f's layout (final tail first) presumably comes from VC7's own rule.
- `UpdateImmobilized_5520A0` (Oct 9, 12 unchanged): the set_xyz call through a static inline taking the source
  `Sprite*` or the `Object*` (12-32), a `Sprite* pSrc` local before/after `pMySprite` (32-162), z/y/x
  `Fix16` locals (12), the null checks written through `field_7C_pPed` each time (12); permuter 1400
  iterations from a private copy of Source/: best 12. Note: the original's `mov 4(%edx),%eax` (no reuse of the
  dying reload register) would fit `field_4` being a coloured live range in eax; no spelling found for it.
- `UpdateImmobilized_5520A0`: the rotation differs only from asm line 157 to 179 (post processed): source lines
  5797 (`field_184_pObj2C = field_7C_pPed->field_184_pObj2C;` reload, orig `edx`, ours `eax`) to 5807
  (`Ang16 rot = ...`, orig eax/ecx/edx, ours ecx/edx/eax). Moving the reload before the
  `field_6C_animation_state = 12` store, after the `pMySprite` local, or dropping that local all move
  other registers too (listing only, not built).
  Scored with `Scripts/quick_score.sh` (base 12): the round-robin model reproduces ours exactly
  (5800-5807 picks edx, eax, ecx, edx, eax, then ax by copy hint; the `mov 4(%eax),%eax` reuse is not a
  pick). The original follows the same rules only if eax is still busy when the 5797 reload and the
  5799 sprite load are allocated, and its `mov 4(%edx),%eax` doesn't reuse the dying reload register,
  so there the reload behaves like a coloured variable (edx), not a round-robin temp. Tried, all 12 or
  worse: the reload as its own local (function-wide, before or after the other declarations), a copy
  local for the set_xyz arguments, a case-scoped `pObj` for the first load (12), `rot` assigned
  directly (34), no `pMySprite` local (18), the reload dropped and the arguments read through
  `field_7C_pPed` (162), and combinations.
  With the full local rules (README: dying sources freed first, pre-merged destinations keep their
  register): the original fits if the 5797 reload is a coloured variable (edx), so `->field_4` can't be
  merged into it and is a round-robin pick (eax). That needs the reload's uses to reach another block;
  reading it at 5807 or 5810 instead of `field_7C_pPed->field_184_pObj2C` does that but changes the code
  (140, 136). The merged early-return block (`Kill_46F9D0 ... return`, kept copy at 6034) makes its
  picks before the reload in both builds.

## Integer scheduling near misses (scheduler pass, Oct 7)

The priority formula is now exact (`Scripts/x87_sched/README.md`). Checked against it:

- `KeyboardLayout::GetLayout_4D6000` (4): after `GetKeyboardLayoutNameA` the original issues `lea ecx,&v2`
  before the two `pwszKLID` byte loads. With our graph the loads score 46/38 (memory +16, height via the
  `dl`/`edx` write-after-read chain into `lea edx,Buffer`), the `lea` 28, so the original's dependency graph
  differs. Not from: swapping the two byte copies (12), `v2` declared first, a `pv = &v2` pointer (before or
  after the copies), a `Buffer` pointer, `u32 v2` (all 4); the permuter, 1,600 iterations: nothing below 4.
- `sound_obj::ProcessOtherObjects_41F520` (2): not the scheduler. Case 13/14 stores `calc_distance` before
  `max_distance` on purpose; the original's order makes VC6 cross-jump fire's tail into this block (TODO in
  the source).
- `Map_0x370::AdvanceAlongRailway_4E6660` (4): `mov %edi,%ebx` is a copy inserted by the colour pass when it splits a live
  range, placed at the start of the `if (pBlock != pPrev)` block; the original has it after the
  `SnapZToRailway_4E65A0` call. Source `pPrev = pBlock` copies there are deleted as dead (4). Moving the earlier
  `pPrev = pBlock` after `MovePosAlongDirection_4E5D10` moves the other copy instead (16); `SetRoadBlockAt` after the `if`
  (1668).
- `PathFinder::ComputePath_554AB0` (4): the `[ecx+4]` load is IL-first in our block (pairs at cycle 0); the
  original has it IL-after the `field_1B_direction` store (a may-alias edge holds it). Writing the store
  first makes VC6 hoist the shared `ypos` load above the `jge` (comment in the source), so this is the
  branch-hoisting optimisation, not the scheduler.

## Cross-jump near misses (FlowOpts pass, Oct 7)

The cross-jump rules are in `Scripts/flowopt/README.md`. Both functions below were checked with the patched C2
(`--rev`/`--rank`) and `jumps.py`.

- **`Map_0x370::ClassifyArrowOnSlope_4E6190` (60 -> 2 with a source change, not applied).**
  - The cause is only the order of the exit's jump list. Reversing it in C2 (`--rev 7:20`) gives an exact match,
    and so does any order with the case 1 returns created last and case 2 after case 3 (outer creation
    orders 3241, 3421, 4321 are all 0).
  - Our source creates them in source order (case 1 first), so case 3/4's copies survive.
  - The 16 inner case orders, `default: return 0`, `return 0` instead of `break`, and outer case order all
    change nothing or also move the layout. VC7 with our source gives the same as VC6, and 9.6f has the
    original's shape, so the difference is in the source.
  - Best so far: `s16 r;`, cases 1 and 2 `r = a6 ? ..;` with `default: r = 0; break;`, cases 3 and 4 `return`
    directly, then `r = 0; break;` after their inner switch, `default: r = 0; break;`, and `return r;`. Every
    jump then matches. Only the shared exit is `xor %eax,%eax` (from `r = 0`) where the original has
    `xor %ax,%ax` (a `return 0`). Any `return 0` in place of an `r = 0` changes the merges (22-68). `r` as
    s32/u16/u32/int and casts change nothing; `s16 r = 0;` hoists the zero (62).
- **`sound_obj::ProcessOtherObjects_41F520` (4).**
  - With the original 13/14 order (`max_distance` first, 28), the join list is
    [default, case 5, 13/14, 4/12, fire, phones, rocket]. Fire is compared with 13/14 first and merges there.
  - Forcing 4/12 ahead of 13/14 (`--rank 215:0,199:1,168:2,188:3,60:4,42:5,24:6`) gives score 0, but `jumps.py`
    shows one `jmp` going to 0x300 instead of 0x32d. So that order is not the whole answer.
  - Joint orders of rocket's and 13/14's last four stores (24): no better than 4. `default` before, between or
    first, and dead statements after the inner switch: 28.
- **`Map_0x370::CloneColumnWithoutBlock_4E8370` (8).** The original has the hoisted `new_idx = field_360; pNew = ...` before
  `mov 0x20(%esp),%al; test`, ours after.
  - The scheduler (`sched.sh`) shows why: both loads are ready at once, and they are tied by an anti-dependency
    on `eax`. Ours has the `do_drop` load first in IL (the optimizer hoists the code common to both arms in
    after the condition), so it goes first.
  - Writing the hoisted statements before the `if` in source gives the original's order (`mov 0x20(%esp),%cl`
    after the `lea`) but a different global allocation (`column_idx` in `ecx`, `this` at `(%esp)`): 323.
    `do_drop != 0`, `(u8)do_drop` and the combined `[new_idx = ...]` form change nothing.
  - Oct 7, reversed (`Scripts/flowopt/README.md`, "head merging" and "memory compares"): the shared code is hoisted
    by FlowOpts after allocation, always to just before the `je`, after `mov al; test al` (split by `0x10723BFD`
    earlier). The scheduler can't swap them (`eax`). Our colour pass already equals the original's (`ralog.sh`:
    same registers for every live range), and that needs `pNew` computed in both arms.
  - `new_idx = field_360_column_words;` once before the `if`, `pNew` in both arms: 1 instruction off (score 44,
    the shifted jumps): everything matches except `cmpb $0,0x20(%esp)` for `mov 0x20(%esp),%al; test %al,%al`.
    `eax` (new_idx, read by both arms' `lea`) is live at the compare, so `0x10723BFD` finds no free byte register.
  - `pNew` before the `if` in any form (`[field_360]`, `[new_idx = ...]`, both statements, either order): 298-323,
    one `pNew` live range changes the allocation. So no form found gives both; the original's IL is unexplained.
- **`AmbulanceTask::UpdateState_4FB330` (2).** Only the `jle` of `field_1C > 500` targets the exit at the end
  instead of the copy after `default`. dupB's first loop didn't move the exit block, because the block before
  it (`state = 5`) falls through. The `<= 500` break/return forms and `break` inside the `if` change nothing (2);
  `return` after the `if` gives 18.

### Exit block placement (dupB, Oct 7)

Rules in `Scripts/flowopt/README.md` ("Duplicating and moving exit blocks").
- **`sound_obj::HandleTrainStationSound_414710` (6)** and **`AmbulanceTask::UpdateState_4FB330` (2)**: in both, **TrainCab matched later (Oct 7, see below).** The original's
  `jcc`s to the exit go to the copy after the success path / `default`, ours to the one at the end. Our last block
  (the `else` store / `state = 5`) falls into the exit, so dupB copies the exit instead of moving it. In the original
  the exit wasn't fallen into when dupB ran. The only matched example found (`Ped::PunchChar_467FD0`, found by
  scanning the build for this exit shape) gets that from an out-of-line `if (A || B) { X; return; }` block
  that FlowOpts later empties by cross-jumping. TrainCab tried: `return;` in the `else` and/or the success path,
  early `if (!pDriver) return;`, `do {} while (0)`, dead statements at the end, `||` and `&&` forms of the distance
  checks, and the store as an `if (!p || <always false>) { store; return; }` block (6); the plain inverted `if`
  (26). The source form that gives a block that is emptied later is not found.

### Permuter sweep and pattern mining (Oct 7)

`permute_sweep.py`, 12 min (about 1,000-1,300 candidates) each on the 16 closest WIPs (4FB330, 4B6390, 4F1660, 4D6000,
4E6660, 418720, 41F520, 427220, 414710, 582480, 5D8470, 4F33B0, 554710, 554AB0, 4E8370, and 4E6190 from its score-2
variant): no improvement on any of them.
- **`SelectPrevHorizontalIdx_4B6390` (4).** The original rereads `field_6E` in the loop condition; ours (and VC7 on our
  source, against 9.6f) reuses `oldCount`'s `si`. The matched `SelectNextHorizontalIdx_4B6330` gets the reload from a
  `u16&` to the field, but there all seven registers are taken (`field_7E` is hoisted into `di`). In Prev the reference
  is hoisted into a spare register instead (28). `s16` old count, `volatile`, a pointer local, a copy from `new_count`,
  the swapped compare, `bool` flag and a `break`: 4-52. A permuter run from the reference form went back to the copy (4).
- **`HandleCarTireScrubSound_418720` (4).** The original applies the inlined `/=` to `GetCarLinearSpeed_43A240()`'s
  returned temporary (the divisor is loaded first, the speed read through the returned pointer).
  `Fix16 speed = pCar->GetCarLinearSpeed_43A240(); speed /= max;` gets the order but reads the stack slot (8);
  `speed = pCar->GetCarLinearSpeed_43A240() /= max;` CSEs `&max` into a register and changes the allocation (120);
  `operator/` forms 114.
- **`ClassifyArrowOnSlope_4E6190` (2).** Matched `s16` functions get `xor %ax,%ax` from a direct `return 0;`. Every mix of `return 0`
  and `r = 0` on the three zero paths (inner defaults, after the case 3/4 inner switches, outer default): 22-90, the
  cross-jumps change.

### Unpaired 9.6f counterparts (Oct 7)

Several WIPs had no 9.6f partner in `match_96f.json` (or a wrong identity pair), so `docs/inlines_96f.md` never
listed their inlines. Two cheap ways to find the partner: the unpaired 9.6f function between the 9.6f versions of
the 10.5 neighbours, and the 9.6f call at the same position in each paired caller (align the callers' call lists).
Three matches came out of it:
- **`Char::TurnToFreeAdjacentFace_54C3E0`** = 9.6f 0x495470 (between 0x495220 = 54C1A0 and 0x495540 = 54C500). Its two switches
  are an inline `RotateFace_491F10(s32* face, bool* clockwise)` with the cases in 1, 3, 2, 4 order (that order
  fixed the case block layout), and the three stores a setter (0x492400). 59 -> 0.
- **`sound_obj::HandleTrainStationSound_414710`** = 9.6f 0x412A20 (call position in 0x413BF0). A get-and-clear helper
  (`Ped::PopTrainStation_4117D0`) is tried twice; the second call always returns 0 in 10.5, but its `return`
  path is what gives the exit block placement described above. 6 -> 0.
- **`ConvertColourBanks_5D7CB0`** was a csv row covering two functions: `call; jmp 0x5D7CC0` plus padding, then the
  body. Split into the thunk and `ConvertColourBanks_5D7CC0` (new csv row), as 9.6f has it (0x4CAEB0 -> 0x4CADE0).
  No other WIP target has code after padding.

Partners found but no gain yet: `CarAI::DetectCarAhead_44D1D0` = 0x42C8B0, `Fix16_Point::NormalizeSafe_442AD0` = 0x420390
(the plain `GetLength_41E260` for both lengths: 124, the per-site variants stay at 52), `DrawGradientSlope*`
4F1660/4F33B0 = 0x46F370/0x46FC10, `MapRenderer::Draw_4F6A20` = 0x472110, `Particle_4C` 53BAC0 = 0x490130,
`Char::ContinueMovementAfterCollision_54B8F0` = 0x49A080.

`LoadStringTbl_5121E0` (52): the original's first loop keeps a dead `edi = (len + 9) & ~1` (9.6f too) that no
source form tried reproduces; a `u32` copy of the parameter and `while` loops give the param-slot reuse but 94.

Follow-up the same day, no gain:
- `Sprite::Draw_59EFF0`: regsearch still 65 (15 nodes short per window, 38 -> 4); already the documented x87 case.
- `CarAI::DetectCarAhead_44D1D0` (134, 16 with the agent/big2 goto variant): 9.6f 0x42C8B0 cross-jumps the per-case probe
  tails too (VC7), and ends with the same `field_2F = idx + 1; if (> count - 1)` clamp, so it adds nothing new.
- `Particle_4C::UpdateAttachedEmitter_state_9_10_53B670` (12): the original's jitter `Ang16` is at 0x12 with 0x10 free;
  a second `Ang16` local (either declaration order), or adding into the jitter itself: 52-100.
- `AmbulanceTask::UpdateState_4FB330` (2): 9.6f 0x473CE0 has no extra helper on the case 3 `else` path. `else if
  (++f1C > 500)`, `<= 500` with `return` or `break`, `return` after the store: all 2; the success path with one
  `HandleObjectiveState_4FAAC0()` after the `if (car)`: 6.

### Larger WIPs and the near misses again (Oct 7, later)

All 96 WIPs scored, plain and `--structure`; the listed 9.6f partners of the big ones (DrawGradientSlope*,
`Draw_4F6A20`, 53BAC0, 54B8F0) add no missing inlines: their unpaired 9.6f callees are the 10.5 MapRenderer
helpers under other names, or plain Fix16/Ang16 operators.
- **`Weapon::fire_truck_gun_5E0E70` (10 -> 0, MATCH).** The flamethrower's shape with the plain
  `RotateByAngle_40F6B0` and `operator+` (171), then `IsTargetHit_41CC70()` for `field_4` (30: the second
  rotation's negate goes out of line), a `pTurret` local (16), `GetDriver_4118B0()` (0 when placed before
  the flamethrower; the permuter found the getter). In source order the flamethrower's inline `operator+`
  had made the add nothrow, so the flamethrower now calls `Add_40AC50`, with `IsTargetHit_41CC70()` for its own
  budget split. See matching_quirks.md, "Two fire truck guns, one opaque add".

### Markers, function order and global initialisers (Oct 7)

- Empty markers: no matched function changes, no WIP score changes.
- The 12 WIPs out of address order in their file (582480, 4B6390, 534700, 540320, 53F4C0, 5121E0, 4E5640,
  427220, 41AB80, 4182E0, 418720, 5D9510) moved into address order: every score unchanged.
- `check_global_inits.py`: kAngZero fixed (0x6FE3C0). Left as found (no code reads them differently):
  `gPedOffscreenDespawnTime_678656` (copied from 0x61A898 at startup), `kZero_67BBE0` (dynamic 0, probably `Fix16`),
  `gCharB4_Saved_TileX/Y` (`kFP16Zero.ToInt()`), `gCyclesPerMs_705334` (SpriteRenderer's rdtsc init),
  `gCollisionDamage_6FE33C` (no original initialiser), the debug bools (one 79-store init at 0x4AB950).
- Address order for whole files: 34 files reordered (pure moves), 3304/3304 and every WIP score unchanged.
- PCH: `/Yc`/`/Yu` builds of Weapon.cpp change nothing. Defining `Fix16_Point::operator+` at the end of
  the TU does reproduce 10.5's EH stores in all Weapon callers (see matching_quirks.md).


## Oct 8: imul operand order from the argument temporary (EmitElectricArcParticle)

- **`ParticleManager::EmitElectricArcParticle_540320` (20 -> 0, MATCH).** The operand of an inlined `imul` that is
  computed first in IL order goes into `eax` (opdump). With `Fix16(s16)` by value, the rng's `movsx`/`shl` stays
  where the argument temporary is defined, before `kAng1_6FD5CC`'s load, so the rng got `eax`. Binding the call
  result as `(const s16&)` makes a 2-byte temporary whose conversion is substituted at its use, after the word:
  the word gets `eax`, and the short temporary gets its own register (`mov %eax,%ecx`, the original's extra copy).
  `Fix16((s32)rng)` gets the order but drops the copy. A `Fix16(const s16&)` constructor also matches here but
  breaks DrawSavedStage_4B5270, EmitWaterSplash_53F060 and Explosion::EmitBuildingDebris_22_23_24_25_542E30.
- `Char::HandlePedCollision_548BD0` (16, unchanged): 9.6f writes every site as `atan2(..).operator+(kAng180)`
  (rhs loaded first), but 10.5 calls `Normalize_406C20` out of line at site 3 and the budget always inlines it
  (122). `(const s16&)` casts, `s16 sum` locals, `Add2` helpers, operator and `+=` forms: 16-178.
- `DrawTexture_5D8470` (8 -> 6 with paren changes on vertex 0/1, not applied): no window limit gives less; the
  rest is priority (vertex 1's `fmul` 184 vs the `y_pos`/`sin` loads 178/160).
- `PoliceCrew::State6_ShutDown_574720` (46, unchanged): 9.6f also keeps `i` in memory; the missing `ebp`
  zero register is decided after colouring (constants get `ebp` in both variants in ralog).

## Oct 8: flags folded after layout (UpdateState_4FB330, TagGameHudUpdate_4DADA0)

Jump threading on a constant flag runs after the reverse-postorder layout (`Scripts/flowopt/README.md`), so a
flag test that later disappears still shapes the block order and the exit placement.
- **`AmbulanceTask::UpdateState_4FB330` (2 -> 0, MATCH).** `bool bHandle = true;`, cleared on the ReInit and
  inc paths, and one `if (bHandle) HandleObjectiveState_4FAAC0();` after the switch. At layout time the inc arm's
  `jle` targets that test block X; the DFS visits X first, so it sits between the `state = 5` store and the exit
  and the store has to `jmp exit` over it. Threading then empties X, so nothing falls into the exit when dupB runs,
  and dupB moves the exit up after `default`'s call (the original's `jle 0x3F`) and copies Handle+ret into the
  cases. Same mechanism as HandleTrainStationSound_414710.
- **`TagGameHudUpdate_4DADA0` (54 -> 6).** `bShow = true` and the first-flash block (59 stored before `= 1`) inside
  the condition's `if`, then `if (!bShow) { clear } else { ... }`: the clear block is reached by the DFS from the
  first-flash block, which gives the original's F1 | F2 | clear | pager clear | rest layout; threading removes
  the second test. Left: `test %dl,%bl` for `test $1,%dl`. The constant 1 web (`bShow = true`, `byte = 1`, `& 1`)
  is coalesced with `bShow` in `ebx`; the original keeps the immediate in the test but `bl` in the store. Casts,
  `% 2`, other flag types (98 for 32-bit), separate flags (22-148): no.
- **`CarThreadTriggers::CheckThreadTrigger_5C8780` (84 -> 70).** Case 3's car branch as two `GetBasePointer_512770` calls (if/else, each
  pushing its own argument, cross-jumped at the call) instead of a ternary argument; case 5 without the `pCmd`
  local, so the `field_8_idx` load takes a fresh round-robin register (`%cx`) and case 5 keeps its own tail. Left:
  the switch head (`dec %eax`) and case 7, which should cross-jump into case 6's ped check; written as a full copy
  (as 9.6f has it) the head matches but case 7 doesn't merge (104): the cjlog shows case 7 failing the first
  instruction compare against case 6 although opdump shows the instruction identical.
- `CleanupSpriteList_5A7080` (20), `AwardPedKilledScore_592660` (77), `GroupAttackPed_4C9B60` (104),
  `ProcessPoliceRadioWordsPlayback_427220` (4): no gain. For 5A7080 the original's A, K, B order is not a reverse
  postorder of the plain loop CFG (K is a leaf, A and B both successors of the `pLast` test), so something folded
  after layout must be involved.
- **`SpriteList::CleanupSpriteList_5A7080` (20 -> 0, MATCH).** The head unlink moved behind a `bUnlinkHead` flag
  tested after the if/else. The DFS reaches the keep block K first (the condition's fail jump); K now leads to the
  flag test and on to the head unlink B, so B finishes before K, and A (unlink after `pLast`) only later from the
  `pLast` test: finish order B, K, A gives the original's A, K, B. Threading then removes the flag test.
- **`PlayerScoreTracker::AwardPedKilledScore_592660` (77 -> 0, MATCH).** The Elvis counter moved into `if (score) {...} else {
  switch (death_cause) }` after the occupation switch (the `goto scored` is gone). `default` is visited first and
  reaches the `if (score)` test, whose target (the death-cause switch) is visited before the Elvis code, so the
  Elvis else arm lands between default and that switch. `score` is constant on every path in, so threading
  removes the test; dupB then moves the dispatch up after army, as in the original. With the layout right (97),
  army's and swat's store order (`bFbi` before `bCop`) made army the shared tail the other cases cross-jump into.

## Oct 8, round 2: cross-jump order and the merge cost check

- **`Map_0x370::ClassifyArrowOnSlope_4E6190` (60 -> 0, MATCH).** `s16 r; bool bFound = false;`, cases 1/2 set `r` and `bFound`,
  cases 3/4 `return` directly, then `if (bFound) return r; return 0;`. Jump threading on `bFound` runs after
  codegen created the jumps; when cases 1/2 are threaded past the test to the exit, their jumps are re-added at
  the head of the exit's predecessor list, so they count as created last (the `--rev` order). The zero paths all
  reach one real `return 0;`, which gives the original's `xor %ax,%ax`.
- **`sound_obj::ProcessOtherObjects_41F520` (4 -> 0, MATCH).** The distance constants written as `Fix16`
  arithmetic, as 9.6f calls them (`emit_distance = Fix16(N) / Fix16(2)`, `calc_distance = (..) * (..)`), and
  case 13/14 back to the original store order. No predecessor-list order could give the original with plain
  constants: the cross-jump has a cost check (`Scripts/flowopt/README.md`) and the extra tuples moved the fire
  case's `max_distance` store id past 0x80, making fire-into-13/14 cost exactly 20 (rejected), so fire merges
  into 4/12 as in the original.
- `Map_0x370::AdvanceAlongRailway_4E6660` (4, unchanged): `ebx` holds a constant-1 web from the top in the original; ours extends
  it to the two `push $1` when `pPrev` is assigned after the call. Folded `bTurned` forms 48.
- **`sound_obj::HandleCarTireScrubSound_418720` (4 -> 0, MATCH).** `Fix16 speed; Fix16* pSpeed =
  &pCar->GetCarLinearSpeed_43A240(); speed = *pSpeed; speed /= max;`. In the `/=` form VC6 loads the divisor
  first, but a dividend that is a memory load through a pointer is evaluated first (54). The copy through a pointer
  to the returned temporary is forward-substituted into the `/=`, keeping divisor-first and making the dividend a
  late load through the returned pointer, as the original. `speed` must be declared before `pSpeed` (else 54).
- **`MenuItem::SelectPrevHorizontalIdx_4B6390` (4 -> 0, MATCH, last-resort form).** A redundant
  `field_6E = field_6E;` at the end of the loop body. Any form that only stops the CSE with `oldCount` gets the
  load hoisted into a free register (28-62); the self-store blocks both CSE and hoisting, then VC6 deletes it.
  Position matters (top of body 42, after the if/else 36). The sibling 4B6330 written plainly plus the same
  self-store also matches, so the original probably had some store/kill there in both.
- `ProcessPoliceRadioWordsPlayback_427220` (4) and `GetLayout_4D6000` (4): unchanged; see the agent notes above
  for the forms tried (dead uses, self-stores, head merging; v2 as array/struct/u32).
- **`TrafficSpawner::SpawnTrafficCar_582480` (8 -> 0, MATCH).** All four cases in the 9.6f shape (`if (!field_8) { pos;
  step = 1; } else { pos; step = -1; }`) plus an explicit `default: break;`. Without the default, the join's
  predecessor list holds the second-arm jumps as case 4, 2, 1 (case 1 oldest), so case 1's `-1` block jumps into
  case 2's. With the default (any position) case 1's jump is created last and becomes P0, and case 2's block
  cross-jumps into case 1's as in 10.5 (a `--rank` C2 forcing that order also gives 0). Case order 1, 2, 4, 3 stays.
- `PathFinder::AddGridCell_554710` (8 -> 4, not applied): VC6 evaluates first the `(a-b)²` term
  whose subtraction has the higher-offset right operand; `(xEnd - x)` puts x first, but the original subtracts
  `x - xEnd`. `ComputePath_554AB0` (8): an unidentified live range 0x19 (prio 40) decides `new_z`'s register.
  DrawGradientSlope S/E (4/8): the original needs one more dependency before the `fmul` of `field_60`.
- **`PathFinder::FindNearbyTileMatchingSlopeType_5552B0` (54 -> 0, MATCH).** `bool bListWasEmpty = true;` cleared
  in the loop body, then `if (bListWasEmpty) return 1; return 0;` after the loop. The original's rotated `while`
  sends its entry test to `return 1` and its bottom test into `return 0`; with the flag, layout and dupB see one
  join (`jcc top; jmp after` at the bottom), threading then splits the exits, and dupB moves `return 0` after the
  bottom test. `return bListWasEmpty;` compiles to `setne` (no branch to thread, 104).
- **`Ped::AttackTargetStateMachine_46D460` (46 -> 0, MATCH).** Explicit `return;` after three of the
  `field_21C_bf.b11` stores. Without them the arms' jumps go to an end-of-if label whose block is only a jump;
  codegen retargets them and re-adds them at the head of the exit's predecessor list, so the else-if's `b11 =
  false` copy became P0. With `return;` an arm's jump keeps its codegen position, the first site's copy is P0, and
  the second merges into it; the other two returns keep the `b11 = true` arm out of T1 (subsets: 38-376).
- `Ped::FindUsableCarDoor_467090` (74, unchanged): needs the `found` block right after the driver loop, i.e. the
  passenger branch with no edge to `found` at layout time; neither folded flags nor per-site copies give it.

## WIP sweep with the logging guards off (Oct 9)

`WIP_IMPLEMENTED` adds a logging guard to the body, so a WIP's diff against `10.5.exe` is
worthless until the guard is gone. With `NOT_IMPLEMENTED`/`WIP_IMPLEMENTED` defined empty in
`Function.hpp`, all 81 `WIP_FUNC`s rank from 2 lines up; none is at 0.

Smallest, all of them instruction scheduling or register allocation, with nothing in the source
left to steer:

- `KeyboardLayout::GetLayout_4D6000` 2, `sound_obj::ProcessPoliceRadioWordsPlayback_427220` 2,
  `MapRenderer::DrawGradientSlopeSouthwards_4F1660` 2, `Map_0x370::AdvanceAlongRailway_4E6660` 2,
  `Map_0x370::CloneColumnWithoutBlock_4E8370` 4, `DrawTexture_5D8470` 4, `PathFinder::ComputePath_554AB0` 4,
  `MapRenderer::DrawGradientSlopeEastwards_4F33B0` 4.

Negatives worth not repeating:

- **Window limits explain none of the current near misses.** `regsearch.py` over the limits
  62..80 on the five smallest, from two different angles (x87-heavy and integer-only):

  | function | diff | best limit |
  |---|---|---|
  | `MapRenderer::DrawGradientSlopeSouthwards_4F1660` | 2 | stock 80 |
  | `Map_0x370::AdvanceAlongRailway_4E6660` | 3 | stock 80 |
  | `DrawTexture_5D8470` | 4 | stock 80 |
  | `PathFinder::ComputePath_554AB0` | 5 | stock 80 |
  | `MapRenderer::draw_bottom_4ED290` | 55 at every limit | stock 80 |

  A lower limit never helps, so none of them is a window-break problem and adding no-op nodes
  (parentheses, `(f32)` casts, `f32` locals) cannot fix them. The leftover instructions are
  priority/colouring decisions inside one window, and the integer-only ones have no no-op node
  lever at all.
- `Map_0x370::CloneColumnWithoutBlock_4E8370` (4): hoisting `new_idx`/`pNew` out of the `do_drop` branches gets the
  original's load order but recolours the whole function (4 -> ~200).
- `DrawPlayerStatsHelper_5D61A0` (7): `s32 width` does give the original's
  `xor %ebx,%ebx; mov 4(%eax),%bl` instead of `movzbw`+`movswl`, but then width lands in `ebp`
  and `base_xpos` in `ebx`, the mirror of the original (7 -> 47). The `s16` comment stays right.
- `ProcessPoliceRadioWordsPlayback_427220` (2): the original keeps a dead load+store of
  `field_552C[idx]` (`PlayAtIdx` reloads it). `volatile s32 old` is what forces it, and that
  volatile store is exactly what pins `cmp $0xF,%al` below it; without `volatile` the dead load
  goes away and the constants move into `ebx` (2 -> ~40). It needs a non-volatile form that
  still keeps a dead store.
- `PathFinder::AddGridCell_554710` (8): the original computes
  `xpos - xEnd` before `ypos - yEnd`. Swapping the terms in the sum changes nothing (VC6 picks
  its own order); `dx`/`dy` locals do give the original's order, but then `v12` keeps a register
  instead of the original's stack slot (8 -> ~90).
- `ExplosionPool::FreeLowestPriority_543690` (12): the two exit blocks differ only in which scratch register holds
  the index. Indexing the early return with `next_idx` (equal to `last_idx` there) gives it its
  own stack slot and a bigger frame (12 -> ~50).
- `ScriptManager::LoadStringTbl_5121E0` (44): the original masks the `u16` parameter
  once into a stack temp and tests that 32-bit (`test %ecx,%ecx; jbe`), where we keep the raw
  parameter in `ebx` and test it 16-bit; it also keeps a dead `(len + 9) & ~1`. A `const u32
  size` local gives the 32-bit test but is enregistered, so it isn't spilled like the original's
  temp, and the dead local is deleted (44 unchanged).

## Call-target mismatches: nothing left to fix (`compare_callees.py`)

Run over the WIPs with a locally generated `target_asm.json`
(`Scripts/bin_comp/gen_target_asm.py`). Every row turned out to be an artifact, so don't start
from this list without checking a candidate by hand:

- Most rows are COMDAT inline copies of `Fix16`/`Ang16` operators: the same code, a different
  symbol.
- `compare_callees.py` aligns the two call *sequences*, so a different call order shows up as an
  insert plus a delete. That is all the `DMA_Video_LoadDll_5EB970` "17 missing `sprintf`s" and
  the `FindUsableCarDoor_467090` "extra `IsDoorAccessible_43AFE0`" were; the call multisets are
  identical (3 and 3).
- Both builds also have to be compared with the `WIP_IMPLEMENTED` guards off, or the guard's own
  `LogFuncAddr` call shifts every alignment.
- What is left is the original calling something **more often than we do**, and in both cases it
  is one source site that 10.5 duplicated during layout, not a missing call:
  `Ped::MeleeAttackStateMachine_46B670` (og calls `eager_benz::AddCash_592620` twice, we call it
  once from the single `AddScore_41DC40(-10)` site; the two original call sites have byte
  identical context) and `Map_0x370::IsMoveOntoSlopeTileBlocked_4E0130` (26 `GetEffectiveBlock_4DFE60`
  against our 25).

So the whole WIP set is codegen-bound: no WIP has a wrong callee, a missing call or a wrong
argument count.

## `DMA_Video_LoadDll_5EB970`: 891 -> 702, and what the rest is

22 `GetProcAddress` sites, each with an error path (`sprintf` into a buffer, `MessageBoxA`,
`FreeLibrary`, `return -1`). The original's shape, per site:

```
push <name>;  lea 8(%esp),%ecx;  push <fmt>;  push %ecx;  call sprintf;  add $0xC,%esp
lea 4(%esp),%edx;  push $0;  push <title>;  jmp <tail>
```

- **The error buffer is declared per failure site**, not once for the function. With one
  function-scope buffer every site is identical and VC6 cross-jumps the whole error block,
  leaving `push <name>; jmp` at each site; declaring it inside the `if` gives the original's
  per-site `sprintf` (891 -> 702). The frame stays `sub $0xF8,%esp` either way, so the slots are
  still shared.
- What is left is **how many copies of the tail the cross-jumper leaves**: the original has 4
  (`or $0xFFFFFFFF,%eax` x4, 9 indirect calls, 19 `jmp`s), we have 11 (23 indirect calls, 12
  `jmp`s). 4 = the three distinct tails the eax/ecx/edx round robin produces for the buffer
  pointer (two picks per site, so the pattern repeats every third site) plus the one for the
  `LoadLibrary` failure, and 19 = the other sites jumping into them. Ours differ in more than
  that register, so fewer of them merge.
- A local for the module handle (`FreeLibrary(hDll)` instead of the global) makes the tails
  merge too far: 2 tails, 5 indirect calls, 814 lines. A function-scope buffer with that local
  is 818. The committed combination (per-site buffer, global handle) is the best of the four.
- The call order of the 22 `Vid_*` loads already matches the original exactly (checked by reading
  the pushed name strings out of both exes).

## `State6_ShutDown_574720`: 46 -> 30

The whole diff was one missing instruction, `movb $0,8(%esp)` at the top of the function: the
original initialises the `for` counter in its stack slot there, and keeps it in that slot
(`mov 8(%esp),%dl; inc %dl; mov %dl,8(%esp)` at the one increment). Declaring `u8 i = 0;` at
the top gives VC6 a known zero that it parks in `ebp` and reuses for every other zero in the
function (46 -> 254), which is what the old comment in the source was about. `volatile u8 i = 0;`
at the top keeps it in memory and gets the store (46 -> 30).

What is left there: the slot is at `0xB(%esp)` against the original's `8(%esp)` (VC6 packs our
byte at the top of its dword, the original's at the bottom), so the use reads it as a byte and
masks where the original loads the dword and masks, plus two register choices.

Later pass (34 by then -> 4, not matched): `u8 i;` uninitialised, `*(volatile u8*)&i = 0;` right after
the `gCurrentCrewPed_6FEDDC` store, plain reads. Only the `movb $0` is one load late (the original
has it between the `field_10` and `field_4` loads; a volatile store is a scheduling barrier, so a
`pSub` local with the store between the two loads puts it before the `field_10` load: 6). Why a
plain top definition gives `ebp` (found with a pop logger hooked at `0x1071AF86`, the colour loop's
pop, plus priolog):
- The colour pass restarts (`1071AEEE`, a new priority computation) whenever colouring or
  spilling returns nonzero, and constants get registers only in the round they are popped. A
  constant in a callee-saved register that nothing else uses is dropped afterwards unless the
  constants sharing it add up to enough weight: zero (w 2) + the `~4` of `ClearPanicking` (w 1)
  in `ebp` stay, zero alone or `~4` + the constant 1 in `ebx` (w 1 + 1) are dropped.
- With `i` defined at the top (any value: `= 7`, `gPoliceCrew_Unused_6FEB48 - 1`, `field_29` all give `ebp`),
  `i` is a byte candidate live from the entry, with w -40, and spilled in round 2. Its references
  make the zero's round-2 priority -94 against the `~4`'s -88, so the `~4` is popped first, takes
  `ebp` (ebx is held by the constant 1), the pass restarts, and the zero (-41 now) shares `ebp`.
  Without the candidate (volatile, or `i` defined just before the loop) the zero is -84, popped
  before the `~4` (-86), takes `ebp` alone, the `~4` gets `ebx`, and both are dropped. Removing
  the `ClearPanicking` call (diagnostic) also removes `ebp`.
- No change (128): `(void)&i`, `u8* pI = &i` for every access, `u8 i[1]`/`u8 i[2]`, a one- or
  two-member struct, an anonymous union with a `u8` or `s32`: all still candidates. Only passing
  `&i` to an out-of-line call stops it (no `ebp`, but the call). So the original needs about +7 for
  the zero (or -7 for the `~4`) in round 2 from some construct that leaves the code alone; not
  found. The permuter run on the plain variant was queued behind other agents and not run.

## `Fix16_Point::NormalizeSafe_442AD0` (52): the frame is 8 bytes too big

Every instruction matches; the only difference is `sub $0x28,%esp` against the original's
`sub $0x20,%esp` and the offsets that follow from it. The extra space is one 8-byte object at
offset 32 that the original doesn't have (slot use: ours 32:2 then 40:4, the original 32:4).
Tried, all worse or no change:

- `Divide_442CB0(length)` instead of `operator/` at both sites: no change (52).
- `Fix16_Point& scaled = MultBy_442C80(128);` (VC6 binds a non-const reference to the
  temporary): no change, so the named copy is not the extra object.
- `Fix16_Point(scaled.x / length, scaled.y / length)` at the return sites, to build the result
  in place: 211.
- `x * x + y * y` instead of `x.Multiply_408680(x).Add_408660(y * y)` in the two
  `GetLength_*_442AD0` inline helpers: 203. The explicit out-of-line form in the source is
  right; don't "simplify" it.


## Round 2 x87 pass (agent b, Oct 9)

- `Sprite::Draw_59EFF0`: **MATCH**. Two fixes: (1) the `Delta_48F8B0` results are `u16` compared with
  `0xFFFF` (the original's `cmp` has an imm16, one byte longer than `s16 != -1`'s imm8: all later jumps
  were off by one); (2) the x87 windows: the old paren form (2 lines) plus `ProjectWorldPointToScreen_First_4BA4D0`
  for the first expansion (point.x through a paren helper, point.y parenthesised, the y line without the
  outer parentheses): `LIM` said window 9 limit 76 + window 10 limit 84, i.e. +4 nodes before the first
  break and -4 between it and the next. Per-change node deltas from `sched.sh -l` logs made the search
  arithmetic; about 20 different 0-score combinations exist.
- `MapRenderer::draw_bottom_4ED290` (123) / `DrawRightSide_4EAF40` (125): the first difference is at the
  out-of-line `ProjectVert_4EB940` call in the second gradient case: the original adds the z sum in place
  (`add %esi,%ecx`, no register pick), ours uses `lea (%esi,%ecx),%edx` (one more round-robin pick), and the
  eax/ecx/edx rotation of every later block is shifted by one. Named y/z temps (418/161), raw `mValue` sum
  or division (423/506), `Fix16::Add_ref` either order for the y and z sums, `kTileTexSize * z` and a raw
  product (580): no gain. Not a window problem (all limits give the same).
- `Hud_Arrow::UpdateScreenPos_5D0850` (86): not x87, the frame/CSE issue already described; not retried.
- `Map_0x370::AdvanceAlongRailway_4E6660` (4): `pPrev = pBlock` after `SnapZToRailway_4E65A0(x, y, &z, 1, 1)` again pushes `%ebx`
  for both 1s; no new lever found.

## Oct 9: thirteen new matches, and what the near misses still need

Matched this round (see `matching_quirks.md` and the commit messages for each trick):
`PedGroup::DestroyGroupArray_4C8E60`, `DrawTexture_5D8470`, `DrawGradientSlopeSouthwards_4F1660`,
`DrawGradientSlopeEastwards_4F33B0`, `sound_obj::ProcessActiveQueues_41AB80`,
`PathFinder::AddGridCell_554710`, `PathFinder::ComputePath_554AB0`,
`Ped::GotoAreaByAnyMeans_469060`, `Sprite::Draw_59EFF0`, `Ped::CallPoliceCar_469FE0`, `DrawPlayerStatsHelper_5D61A0`,
`MapRenderer::DrawRightSide_4EAF40`, `MapRenderer::draw_bottom_4ED290`.

Levers that did it, beyond what this file already lists:

- **Regalloc priority tipping by adding definitions or blocks.** A local assigned in both arms of
  an if (instead of init + `+=`) gets an extra def and outranks competitors (554710). Writing a
  label-shared tail out per case, or duplicating a fail tail in each branch, adds blocks for
  priority counting; VC6 cross-jumps the copies back together after allocation, so the code is
  unchanged (554AB0, 469FE0). This also works for a constant's register (469FE0: zero went from
  priority 2, dropped, to 10). `priolog` shows the numbers.
- **Round-robin rotation.** Removing a no-op `Fix16(x, 0)` construction removed one register pick
  and fixed the eax/ecx/edx rotation for the rest of the loop (41AB80).
- **Combine "worse" ideas.** 469060 matched with two changes that were each recorded as worse alone.
- **`cmp %bl,%al` on a call result** comes from comparing a byte variable:
  `u8 bFound = 0; if (...) bFound = Call(); if (bFound)` (469060, 469FE0).

Near misses, new findings (not matched):

- `PoliceCrew::State6_ShutDown_574720` (2 lines): `u8 i;` with no initialiser, accessed through
  a `const u8&` inline, and `*(volatile u8*)&i = 0;` after the `gCurrentCrewPed_6FEDDC` store.
  A volatile store isn't counted as a use of constant 0, so there's no `xor ebp,ebp`. Left: the
  original places `movb $0,8(%esp)` between the `field_10` and `field_4` loads; volatile stores keep
  their order relative to other stores, so it can't be moved there.
- `TagGameHudUpdate_4DADA0`: a volatile store of the 1 changes nothing; even with the constant-1
  live range forced to priority -2 it still gets ebx and `test %dl,%bl`.
- `CarAI::DetectCarAhead_44D1D0`: `goto tail_1/tail_2` in both probe switches gives 16 lines
  (from 150). Left: `last` (prio 52, its `dec` folded into itself) beats `next` (36, its `inc`
  folded into the dying `arrow_idx`).
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180`: pParam2 prio 5 vs zero 4 is the whole problem.
  Taking the first `GetBasePointer` argument from `pCmd->field_8_unsigned_1` gives the right
  registers but loses the separate `mov gBasePtr,%eax`. Untried: one more value referenced in the
  2nd or 3rd SetUniNum block.
- `CarAI::ScanAheadForObstacles_452060`: a local's slot size comes from its first reference in
  IL order (`lea` or dword access = 4), so a ctor-built `Ang16 v83(&v86, 0)` is always size 4.
- `CarAI::FollowRoadDirection_44A1F0`: the only real difference is which of two
  `SetGoStraight(); return;` copies in the right_3/east_3 case VC6 keeps.
- `Map_0x370::CloneColumnWithoutBlock_4E8370`, `AdvanceAlongRailway_4E6660`, `GetLayout_4D6000`, `ProcessPoliceRadioWordsPlayback_427220`,
  `FreeLowestPriority_543690`: retried, nothing new.
- `SetGamma_5D9910` and `TextureCache::ReadTextures_5B92E0` would match only by removing code
  kept on purpose for the standalone exe (see their source comments); left as they are.

## `ParticleManager::EmitBloodBurst_53E450`: only the frame is wrong (61 lines)

Every instruction matches; the frame is `sub $0x50,%esp` against the original's `sub $0x68,%esp`
and every esp-relative offset is shifted by exactly 24. The shift is uniform, so the original's
extra 24 bytes sit at the **deep end** of the frame, i.e. six more compiler temporaries, not
named locals. The `/FAs` frame table shows ours reusing slots heavily (`-84` holds `$T58406`,
`$T58410` and `$T58418`), so the original's temporaries overlap in lifetime where ours do not.

Tried, all worse:

- `Ang16 rotation` / `Ang16 half_step` locals for the rotate argument: folded into the same
  temporaries, frame unchanged, 61 -> 427.
- A loop-local `Fix16_Point burst` instead of reusing `vector`: frame 80 -> 92 (the right
  direction) but the per-iteration construction costs 61 -> 496.
- The six by-value `New_53E3C0` arguments materialised into locals, to keep six Fix16 slots live
  at once: frame only 80 -> 84, 61 -> 505.

What it needs is six more *temporaries* with overlapping lifetimes and no extra code, which is a
property of how the original's expressions nest, not of a local declaration.


## Round 5 (Oct 9): cross-jump agent

- **`CarAI::FollowRoadDirection_44A1F0` (122 -> 0, MATCH).** `return;` right after the first `SetGoStraight_42ABB0()`
  of right_3/east_3 (the `v17 <= kFpPoint4_6779C8` arm). That jump no longer goes through the nested end-of-if labels that
  are retargeted to the exit, so it is created in source order, the later copy (the `else` arm) becomes the cross-jump
  target, and the first copy jumps into it as in the original (122 -> 70). The second change, `return;` after
  left_4/south_2's `TurnClockwise_42ABA0()` (either arm works), fixes the one remaining jump (west_4's `je` into the
  right_3/south_2 copy). Found by adding `return;` after every call site, one at a time, on top of the first change:
  all other sites stay at 70. Earlier notes said "return in either arm: 122"; that was the other arm or another base.
- `Ped::FindUsableCarDoor_467090` (74): ildump shows the loop pass duplicating the `IsDoorAccessible` test as the loop
  head (the do-while's first block exits the loop). A `for`/`while` driver loop gives the original's loop shape
  (`jb top`) but 216: the return-0 exit then directly follows the latch (dupB moves it there because `found` is the last
  block). `found` has to be laid out between the driver latch and the passenger branch, which needs the passenger code
  to have no edge to `found` or to the shared `return 1` block at layout time; per-site copies of the store + `return 1`
  still share one return-1 join (cjlog), and flag variants are all 74.
- `CarThreadTriggers::CheckThreadTrigger_5C8780` (70): with case 7 written out (104) the case 7 tail is `mov 0x1C(%esp),%edi`
  (pCar reload) then the state store, case 6's store then reload, so the first compare fails. `break` after any
  state store, an early `!= ped_3` break, an empty `else if`, all 104 or worse.

Round 5 findings from the other agents (not matched):

- `PoliceCrew::State6_ShutDown_574720`: a plain `i = 0;` between the `gPoliceCrew_Unused_6FEB48 = 1` and `gCurrentCrewPed_6FEDDC` stores (with `i` read through the `const u8&` inline) puts `movb $0` exactly where the original has it, but the zero then takes `ebp`. priolog: zero at -41 (plain) / -85 (volatile), w=2, ebp in both. Making the other zero stores volatile doesn't help.
- `Map_0x370::CloneColumnWithoutBlock_4E8370` (8 at head): hoisting `new_idx`/`pNew` fixes the head; `column_idx` then goes to prio 9 / `ecx` instead of -7 / `eax`.
- `Char::HandlePedCollision_548BD0`: `Ang16 res;` declared at the function top with `res = atan2(...)` at the `kAng180 + atan2` site gives the original's operand order but loads instead of `add (%eax),%cx`.
- `TagGameHudUpdate_4DADA0`, `FreeLowestPriority_543690`, `GetLayout_4D6000`, `ProcessPoliceRadioWordsPlayback_427220`, `UpdateImmobilized_5520A0`: pointer-param inlines and more spellings tried, no change.
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180`: the constant 8 shared by `CanAllocateCarOfKindWithSpare_446870(8)` and the tail's `ReassignAllocatedCarType_443EE0(8)` is one live range worth +18 to pParam2 in the tail block. Changing either 8 to 9 (diagnostic only) gives the original's ebx/esi/edi. pCar's ecx comes from its preference for the else-branch `Reassign(8)` `this`. Writing the despawn checks like `MissionCleanUp_502DC0` gives identical code but lowers zero to 2.
- `CarAI::DetectCarAhead_44D1D0`: `last` keeps a separate load + `dec` because `arrow_count` is address-taken; `next` would need `arrow_idx` to be memory-resident too (it's a returned value, no source form found). Equal priority would suffice (next has the higher tie-break).
- `PedGroup::GroupAttackPed_4C9B60`: pPed's live range is ~-11 (one use in loop 1), so it fails and splits; the original keeps pPed in edi and spills the list pointer into pPed's argument slot.
- `Hud_Arrow::UpdateScreenPos_5D0850`: the inline-budget cause is found: writing `get_camera_434900` out as an if/else and keeping `atan2_40F790` gives the original's 14 out-of-line calls, and `const Fix16& r = field_10_radius_pos;` reproduces the original's field reload. But the frame is then 0x3C instead of 0x38 (the projection's `Add` return temps don't share slot 0x10 with `distance`), so the score gets worse (86 -> 128+). Next: slotlog on the `$T` Add returns.
- `Hud_Arrow::UpdateScreenPos_5D0850`: MATCH (86 -> 0). Plain `GetLength_41E260`, the plain
  `ProjectWorldToScreen_Hud_4B90E0` and `get_camera_434900` written out as an if/else (inline budget, as above),
  plus three slot/register fixes: `Fix16 distance; distance = GetLength();` (initialised, `distance` stays the
  inline's return target and its slot is held to the function end, so no projection temp reuses it: frame 0x3C;
  assigned, the return temp shares the atan2 temp's slot and the frame is 0x38), `Fix16 factor; factor = ...`
  (gives `mov 0x60(%edi),%eax; imul %ecx`), and `Fix16& radius = field_10_radius_pos;` for *both* radius uses
  (reloads the field into `ebx` before `__allshr` and spills the product, as the original).

## Round 6 (agent a)

- `Weapon::TraceBeamToHitTarget_5DE4F0` 222 -> 99 (difflines 138 -> 71). (1) The length is not `GetLength_41E260`: the original
  calls `Abs_436A50` at both zero checks, inlines `y * y` and calls `Multiply_408680`/`Add_408660`/`SquareRoot_436A70`
  (`BeamLength_5DE4F0`, a single budget cut-off can't give an out-of-line Abs of size 57 and an inline `operator*` of
  size 57 at the same level). (2) Block scopes: `dist` in an inner block (shares slot 0 with `i` and the atan2 return
  temp), the steps/loop part in a block after the atan2 statement (its argument temps then share slots with
  `angle`, the cos temp and `step_y`). (3) The original stores the step length to the stack once after the two joins:
  `step_y = step_len; PolarToCartesian(angle, step_y, step_x, step_y)` gives that (a separate `Fix16 radius` copy
  gives the 0x24 frame but `angle` keeps `ebx` and the `dist << 14` temp loses it, 151). Left: frame 0x28 vs 0x24
  (`step_y` has 4 memory refs and sorts before the atan2 temps; the original's slot list needs it after them),
  and round-robin shifts in the `car_2` tail and the `i++` (`al` vs `dl`).
- `SetWindowedMode_5D9510` (14): `regsearch.py --range 20:80` finds an exact match at window limit 37 (window 4 cut
  after the `window_height` load, so the RECT loads can't be hoisted above `push $0x316`). With the stock limit that
  needs 43 more nodes before that point in the block (or a label there); dead `f32` locals and inline wrappers for
  the API calls add none. Unexplained which source construct does it.

Round 6 findings (not matched):

- `Char::GetNextRotationToward_550F60`: the per-case registers are round-robin temps; the target takes 5 picks per case, ours 7 because each return's reload is an extra pick. Writing each case as `return Ang16(cond ? rot + v12 : rot - v12);` fixes the rotation in every case block. What's left: the return copy (join pointer prio 14 takes eax before the return pointer, prio 12 tie 210) and the final `inputAng > rot` tail, cross-jumped into the else arm in the target and the then arm in ours.
- `Char::HandleCarImpact_5538A0`: a constant-0 live range (prio -18) still gets ebx; the target has no zero register. `field_267` byte test is the first candidate for the extra saving ref.
- `Char::ContinueMovementAfterCollision_54B8F0`: late push of ebx/ebp/edi, and our `set_xy_lazy` + return tails cross-jump where the target keeps them separate.

## Ped.cpp round 6 (worker d)
- `Ped::IsPedAThreat_465D00` 142 -> 0 (**MATCH**). The register rotation in the two `player_idx` blocks and the
  `mov (%eax),%eax` (merged) deref before `cmp kFpOne` came from the MaxAbs code: the original inlines
  `Fix16::MaxAbsDistance_42A6B0(x, y, pTargetPed->get_cam_x(), pTargetPed->get_cam_y())`, with both inner
  unary minus and `Max_41E130` out of line. That cut-off needs a nested budget of 218..279, i.e. about 10
  top-level sites after the call: `get_idx_4219D0()` at both IsRespect sites and `get_wanted_points_433DC0()`
  at the three `0x258` compares give it (inl.sh: sites_left 5 -> 10). The target getters fix the load order
  (diff_y in eax). Adding `GetInternalObjective_403A90()` too (13 sites) sends Abs out of line.
- `Ped::HandlePedHitByObject_45D000` (137, unchanged): its 0x4614E0 call is MaxAbsDistance's out-of-line copy, so
  the inline copy can call `Fix16::MaxAbsDistance_42A6B0(..., get_cam_x(), get_cam_y())` (COMDAT copy, accepted by the
  verifier): 139. Left is still a one-pick rotation (ours is one round-robin pick ahead from the MaxAbs compare
  on, which also stops the `5 * mult` TakeDamage tail from cross-jumping into the `lea (%eax,%eax,4),%edx` copy).
- `Ped::UpdateMovementTowardsTarget_4672E0` 560 -> 206: the waypoint distance test is
  `Fix16 a1 = Abs(dist_1); Fix16 a2 = Abs(dist_2); if (Max_41E130(a1, a2) < kFpHalf_678790 ...` (the original
  stores both Abs values and selects a pointer to one). Left: the layout of the path switch. The original has
  no gotos there: by reverse postorder its out-of-line blocks (dist, null path, LINE_54E) are copies that
  FlowOpts cross-jumped into the LINE_3A9 / LINE_3D9 code, but a version with every tail written out (310) and a
  goto version with LINE_3D6/LINE_41C/LINE_526 labels (247) are both worse. Also a dead `mov 0x28(%esp),%al`
  (type) in the `bUnk1 = true` arm.
- `Ped::MeleeAttackStateMachine_46B670` (454): AddScore spellings in the health >= 20 mugger block (direct
  `AddCash_592620`, a `Player*` local, `if (++count > 9)`, an explicit `return`) don't stop it merging into
  the else-if copy. The +2 callee penalty is only the Max_41E130 COMDAT name.

## Agent tiny (dead stores, scheduling)

- **`sound_obj::ProcessPoliceRadioWordsPlayback_427220` (4 -> 0, MATCH).** The dead store survives DSE when the
  local is address-taken in an expression that folds away only late: `PlayAtIdx_58E7F0(field_552C_radio_word_queue[cur]
  + (&old - &old))` keeps a plain store, so the `cmp $0xF,%al` is free to go before it as in the original.
  `(void)(&old - &old)`, `if (&old != &old)`, `(u32)&old & 0`, a dynamic-index local array (store kept, 78), a struct
  with an empty dtor (store kept, but adds an EH frame: 70), `const&` bound to rvalues, an inline with an unused
  by-value parameter: all lose the store or add code.
- `KeyboardLayout::GetLayout_4D6000` (4, unchanged): raw sched log: the lea is op 18 at 28 (no mem term), the
  byte loads 46/38, and both are ready at e2 after the call, so lea first needs the loads to have an extra
  predecessor (or a window break between lea and loads). Not from: `/G3`-`/G6` (4, `/G6` 10), `strcpy(Buffer, "  ")`
  (58), `(void)`/`BOOL ok =` on the call, `char* p` walking KLID, a loop copy (26), `(u8)` casts, casts on the sscanf
  args, `if (sscanf(...))`, `*(s32*)Buffer =` init, `s32* pv = &v2` before the call, `char*` aliases for KLID or
  Buffer, `if (call || 1)` around the copies, `&x - &x` terms in any index/argument, a dead `f32` local, volatile
  KLID (12), Buffer (16) or v2 (8).

## Agent missped (Ped door search, STORE_CAR_INFO)

- **`Ped::FindUsableCarDoor_467090` (74 -> 0, MATCH).** No goto at all: both branches use `for` loops with
  per-site `field_24C_target_car_door = door; return 1;` copies, **and the passenger branch ends with an explicit
  `return 0;`** (as the driver branch already does). Without that last `return 0` the passenger copies win the
  merge and `found` lands at the end (216); with it the driver's copy survives, laid out right after the driver
  loop's own `return 0`, as in 10.5 and 9.6f. A goto version with a separate passenger `pfound:` label after the
  same `return 0` also matches. The old `do/while` form duplicated the accessible test as the loop head.
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180` 103 -> 80. Kept: (1) first argument from
  `gBasePtr_6F8070->field_8_index` (as the matched siblings): the original's `mov gBasePtr,%eax ... mov %eax,%esi`
  prologue; (2) no `pCar` local, the car is `pParam2->field_8_car` everywhere after the store (forwarded): pCar gets
  eax and the else branch gets the `mov %eax,%ecx` copy; compare as `gStoredCar_6F7560 != pParam2->field_8_car`;
  (3) the tail is `if (!is_bus(car)) car->LockoutThiefUnlessPermanent_475C40();` (fixes the else branch temps);
  (4) despawn checks written with `IsDeactivated_4214D0`/`MarkForDespawn_421470`/`DespawnSoon_421490` like
  `MissionCleanUp_502DC0` (no `four` local; same code). Left (priolog): pParam2 prio 7 vs zero 2, so pParam2 takes
  esi and the constant 4 gets no register (the original: zero esi, 4 edi, pParam2 ebx). Changing `CanAllocateCarOfKindWithSpare_446870(8)`
  to 9 (diagnostic only) gives pParam2 3 / zero 4 and score 20; the rest is the constant 3 (ours edx, original ecx:
  the gStored reload live ranges, prio 12-14, are coloured before it at prio 7). Explicit despawn chains raise
  pParam2 (11); `has_car`/`get_car` inlines, a store-car inline helper and `&&`-merged null checks change nothing.

## Agent carai (CarAI ScanAhead / ReactToNearbyCar)

- **`CarAI::ScanAheadForObstacles_452060` (32 -> 0, MATCH).** Rewritten in its 9.6f shape (0x431C10, found as the
  only caller of 9.6f's ReactToNearbyCar 0x431770): every rotation is `Ang16::PolarToCartesian_41FC20(angle, radius,
  v9, v10)` into one `v9`/`v10` pair, then `set_xyz_lazy(v9 + x, v10 + y, new_z)`; the first radius is the temporary
  `v1 + kFpThreeQuarters`; the 0x80 branch angle is `field_10_angle + kAng32_677A3A.MultiplyByFix16_401CB0_ctor_ool(
  Fix16(turn_direction))`. That temporary `Ang16` (the inline's return value, read back from memory) is size 2 in the
  slot list, so it opens slot 1 before `new_z` (4 refs): with the old named `Ang16 v83(&v86, 0)` (size 4: its first
  IL reference is the ctor's `lea`) no source order could put the cosine temp at 0x0 and `v7` at 0x4. The inline budget
  then left one sine multiply too many inline (3rd kFpHalf rotation, nested budget 57, needs <= 56): two free sites
  fixed it, both from 9.6f: the `gCarAIProbingAhead_6771DC = 1/0` stores go through a setter (9.6f 0x42ACE0, a Car method there;
  here a file-local `SetByte6771DC_42ACE0`) and the react switch reads `GetType_416B40()`.
- **`CarAI::ReactToNearbyCar_451980` (96 -> 0, MATCH).** `Ang16 v21; v21 = atan2(...)` plus `v27 = v21 + kAng180`
  (9.6f's operand order) puts v21 in bp (140 alone: `cBC`/`v2` then swap edi/ebp and the field_0_car spill is split),
  and the permuter supplied the rest: `TryHonkHorn_4416D0(2)` once after each of the two
  `if (field_24_flags & 0x200000) {flag1 = 1;} else {...NeutralGear...}` pairs instead of in both arms.
- Tooling note: the slotlog/ralog/priolog C2 variants can be built outside build_vc6 by setting `patch_c2.X` and
  passing `X87_C2=../../../../../<abs dir>/<variant>` to sched.sh.

## `CarAI::DetectCarAhead_44D1D0` (committed, still WIP)

The `goto tail_1`/`goto tail_2` fix found earlier (round 6, "not committed") is now applied: both probe
switches end every case with `goto tail_N;` instead of `break;`, with the label on the first statement
after the switch (where `break` would land anyway). This keeps the north copy of each switch's merged
tail, matching the original, instead of the west copy `break` keeps (see matching_quirks.md, "Which copy
survives can also depend on how the cases leave the switch"). ratio 0.937 -> 0.994 (all switch-merge
differences gone).

Left (16 lines, unchanged from the earlier analysis): `next_idx`/`last_idx` in the tail-2 epilogue swap
`al`/`cl`. `last_idx = arrow_count - 1` is a separate load + `dec` because `arrow_count` is address-taken
(passed as `&arrow_count` to `CountConsecutiveArrowBlocks_4410D0`); `next_idx = arrow_idx + 1`'s `inc`
folds into the dying `arrow_idx` register instead, so the two live ranges get unequal colour-pass
priority (52 vs 36). Declaration order (`next_idx`/`last_idx` either way) makes no difference, confirming
the priority comes from the address-taken/register-resident asymmetry, not source order. Giving
`arrow_idx` a source form that also makes it memory-resident (so both live ranges get equal priority,
tie-break then picking `next_idx` first as the original does) still has no source form found.

## `CarAI::UpdateStateMachine_44E560` (still WIP, still `NOT_IMPLEMENTED`)

Huge (~1370 line) car-chase state machine, scored 0.377 by `compare_target_asm.py` with
`NOT_IMPLEMENTED` stripped (frame `0x13c` vs our `0x12c`). `objdiff-cli` (built from the local
`10.5.exe` with `generate_target_asm_for_objs.py`, since the `claude/target-asm` branch didn't exist
this round) gives a cleaner instruction match-percent, 80.66%, and shows a real, repeated pattern:
every `Ang16 angle = X - kAng180_677ADE;` / `X - kAng90_6779E4;` style construction (feeding
`PolarToCartesian_41FC20`) compiles, in the original, to a call to the named out-of-line
`Ang16::Normalize_406C20()` (already a real `MATCH_FUNC`, used explicitly like this all over the
codebase - see `CarPhysics.cpp:1577`, `char.cpp:2486`), while ours falls back to the generic,
unnamed `Ang16::Normalize()` out-of-line copy once the nested inline budget for the normalizing
`Ang16(const s16&, s32)` ctor runs out (`Scripts/inline_budget/inl.sh`, nested budget 17 down to
14 and lower at each site). Rewriting those 11 **subtraction** sites (5x `- kAng180_677ADE`, 6x
`- kAng90_6779E4`) as `Ang16 angle(a.rValue - b.rValue); angle.Normalize_406C20();` (construct via
the non-normalizing `Ang16(s32)` ctor, call the named method explicitly - the same idiom already
used at the cited call sites) moves match-percent 80.66% -> 81.05%, with no change to `build.py`'s
3359/3359 (confirmed with `--single_cpp` + a direct `objdiff-cli` diff against
`Source/CarAI.cpp.obj`, which is where `--single_cpp` actually writes its object, *not*
`build_vc6/CMakeFiles/gta2_lib.dir/...` - that one is stale until a full relink).

Tried and reverted (each individually, each made it worse): the same transform on all 6
**addition** sites (`+ kAng90_6779E4`, -> 79.21% in bulk; the single worst site alone,
line 3116, -> 80.22%), and the 3 one-off expressions `v240 = v248 + kAng90_6779E4`,
`v240/v244 = ... - kAng4_677CE2` (chained), `v240 = v244 + this->field_10_angle` (each -> ~79.6-80.3%
alone). So only genuine **subtractions** against these two constants benefit; the additions and the
chained/one-off expressions already inline correctly in the original and forcing them out-of-line
the same way regresses. No source-level reasoning found for why `-` differs from `+` here -
empirical only. The remaining ~13 out-of-line `Normalize` mismatches (scattered through the back
half of the function, all on `+ kAng90_6779E4` sites) were deliberately left alone per the above.

This is real, measured progress (not a full match - the function is enormous and has plenty of
other diffs, mostly ordinary register/scheduling noise) but isn't close to flipping to `MATCH_FUNC`.
Next step for whoever picks this up: audit the back half of the function (lines ~3800-4312) the
same way - the `inl.sh` trace and `objdiff-cli` diff are the fast path, not guessing from the
Python diff.

Follow-up (same round): tried each of the 6 `+ kAng90_6779E4` sites individually (not just in
bulk) and the `v240`/`v244` one-offs individually - every single one regressed alone too, so it
isn't a bulk-averaging artifact; these really shouldn't get the same transform. Checked the 9.6f
pair (`UpdateStateMachine_42D820`, already in `docs/inlines_96f.md` with its own prior note: "PolarToCartesian
sites (many += into globals) and 4463C0..4465B0 helpers not done" - this session's finding is
exactly that gap). `add_96f_target.py 0x44e560=0x42d820` + `show_96f.py 0x44e560` dumps it
(needs `dump_fingerprints.py` and `match_96f.py` run first, since `match_96f.json`/
`fingerprints.json` aren't checked in). 9.6f confirms the overall call shape (`ang16::subtraction_
40E5D0`, `PolarToCartesian_41FC20`, `Fix16::add_40E530` for the `+=`s, `MaxAbsDistance_42A6B0`)
but - because 9.6f barely inlines anything - doesn't expose 10.5's inline-budget-driven
named-vs-generic `Normalize` choice directly, so it didn't explain the `+` vs `-` asymmetry either.
Left unresolved.

**Measure with the linked exe, not objdiff's percentage.** The real metric (`compare_target_asm.py`
with `NOT_IMPLEMENTED` stripped) for this change is 0.377 -> 0.477, so it does help. But the same
"named out-of-line copy" idea applied elsewhere looked good in `objdiff-cli` and was wrong:
`Ped::CalcApproachPointNearTargetPed_4645B0` (`angle += k` -> `rValue +=` + `Normalize_406C20()`,
objdiff 71.9% -> 77.4%) is 0.528 -> 0.445 in the linked exe; `Char::HandleGenericCollision_54A530`
(`Subtract_436A00` in `RotateAndTranslatePoint_OOL_42A720`, objdiff 79.1% -> 92.7%) is 0.855 -> 0.735;
`Object`'s `get_x_y()` -> `get_x_y_443580()` is unchanged (0.721, 0.863). The verifier
(`post_process_asm.py`) renames every address, call targets included, to `stable_name_N` in order of
first use, so a call to the generic out-of-line copy (`Normalize`, `operator-`, `get_x_y`) and a call
to the named one compare equal as long as the same targets are called in the same places. objdiff
compares symbol names and counts every such call as a mismatch. A name difference objdiff reports is
not a difference the verifier sees; only the codegen around it (inlining, temporaries, scheduling)
is. Those three changes were reverted.

## Car / CarAI / PublicTransport / TrafficLights pass (Oct 10, agent car7)

Scores are `quick_score.sh` lines. No new match; all source left as on the base.

- `CarManager::SpawnCarOnRoadNetwork_4458B0` (2): the `lea` operand order is a symbol rank, found with the
  `opdump` C2 variant (boundary 10765a67): in every inlined commutative add of Car.cpp the first operand is
  the lowest of kind-3 compiler temp < kind-7 global < kind-4 block-local < coloured local/param. The matched
  `SpawnBusAtValidRoadPosition_4453E0` has (one, ground_z) from the same source line; the original 4458B0 has
  ground_z first, so its ground_z is an expression temporary, not a named local. Every spelling that tries to
  make it one copy-propagates back to the local (`const Fix16&` binding, `Fix16(ground_z) + one`,
  `Add_ref(Fix16(ground_z), one)`, raw `mValue` sum, `one + ground_z`, a by-value `SetZRange(rect, Fix16 z)`
  inline, declaration after width/height/rect): all 2. Function/loop-scope `Fix16 ground_z;`: 254. The spawn
  block as a static inline taking z by value straight from the call: 530.
- `CarAI::DetectCarAhead_44D1D0` (16): ralog shows `next_idx` is a piece of arrow_idx's split live range
  (prio 24, tie 260) that only takes ecx because of a weight-1 ecx preference (score -1); `last_idx` (prio 6)
  then gets eax. The preference's source is unknown. `next = arrow_idx; next++`, s8 locals with u8 compares,
  function-scope locals: 16; `!(next <= last)`, last-first with `next > last`: 18; compare on the field: 84/96;
  a `Min_u8` inline: 76.
- `TrafficLight::Init_5C1D00` (738): the frame is 4 bytes bigger because ours CSEs both `y & 0xFF` and the
  shifted `Fix16(y)` (used at the north light's y argument and the two `Fix16 yOff(y)` inits); the original keeps
  only the int and shifts at every site. `Fix16((s32)y)` / `Fix16(y << 14, 0)` at the FindGroundZ call: 734;
  `s32 yi = y`, `Fix16 yOff = Fix16((s32)y)`: 738.
- `PublicTransport::SpawnTrainsFromStations_578860` (601): the original reads `stop_point->field_2_y`
  (byte, kept in a stack temp) and `kTrainStopBlockOffset_6FEF88` (ebx) before the __allmul/GetWagonType calls and does the
  zext/shl/add after them; ours finishes the sum before the calls. `dword + Fix16(y)`, `mul + Fix16(x)`, a `u8 sy`
  local: 601 unchanged.
- `CarAI::ManageTrafficCarDirection_448CE0` (1897): the original holds the constant 0x10 in ecx across the
  first switch (`or %ecx,%eax` at the 8 `|= 0x10` sites); ours folds `or $0x10,%al`. Literal signedness,
  `flags = flags | 0x10`, a `u32 flag` local, `SetBit(u32&, u32)` / `const u32&` inlines: 1893-1897.

## Object_5C / ParticleManager / Particle_4C pass (Oct 10, agent obj7)

Scores are `quick_score.sh` lines (same with `NO_PCH=1`).

- `Object::IntegrateHorizontalMovementAndCollisions_524630` 136 -> **2** (kept). Four changes, each
  checked alone: the three loop hits as `goto LABEL_48` instead of `break` (114: with `break` the exit label
  is a jump-only block, its jumps are retargeted and the cross-jump keeps the wrong copy; see
  `Scripts/flowopt/README.md`); `if (v50 == 1) { rounding; inner hit } else { hit }` (108: the cross-jump keeps
  the copy written last, the original keeps the `v50 != 1` copy as the full block and the inner hit as the
  `lea; jmp` stub); the loop-top saves as `x; y; ang` (100); `Fix16 step = v52;` as the first statement at
  LABEL_48, before `set_xy_lazy` (2: the original loads v52 into edi right after ComputeWallHitSide and skips
  the do-loop's header load on entry).
  Left: the latch. Original `jle top; jmp tail`, ours `jg tail; jmp top`. From ildump (`0x10706181` boundary):
  a `do {} while (++a2_ <= t)` is `jcc->top; jmp tail` before the RPO pass and gets flipped by it; a rotated
  `for`/`while` bottom test is created after it and keeps `jcc->top`, but the while's top test (still there at
  DFS time) jumps to the exit, so the tail block is visited first and laid out at the end (`jl 0x573`), where the
  original has it between the third hit block and the do-loop. `if (t < 1) { LABEL_56: tail }` + `while (1)` +
  `if (++a2_ > t) goto LABEL_56` is the only shape found that puts the tail there. Tried: for/while after that
  if with `goto LABEL_56` after the loop (VC6 folds the two tests, tail at the end), `if (t >= 1) { do..while }`,
  `do..while; goto LABEL_56`, `if (c) continue; goto`, duplicated tail blocks (no cross-jump, inline copy), a
  `for` on `tries` for the inner loop. Not a trade: the four changes above don't touch the latch.
- `Object::HandleSpriteZCollision_5238B0` (146): looked at only (see the Oct 9 mixed2 entry); the
  `je X` is the cross-jump of the LABEL_10 then-arm into the non-slope copy, which the original avoids because
  its then-arm stores `%al` (field_50 known == 1) and so differs at cross-jump time.
- `Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0` (463), `ParticleManager::EmitFlameStreamSegment_53F4C0`
  (151), `GunMuzzelFlash_53E970` (444): scored and read only, no new idea beyond the logged ones.

## Object_5C pass (Oct 10, agent obj8)

- `Object::IntegrateHorizontalMovementAndCollisions_524630` 2 -> **MATCH**. The latch: `jle top; jmp tail`
  can only come from loop rotation (the RPO pass `0x10706181` inverts every `jcc->top` back edge to
  `jcc(!c)->tail; jmp top`, with a `jmp tail` stub when the tail is not adjacent; the rotated `for`/`while` test
  replaces the `jmp top` afterwards), so the loop is `for (u8 a2_ = 1; a2_ <= t; a2_++)` with the no-hit tail after
  it. That alone puts the tail at the end (the for's exit edge is visited first, obj7's V21/V60). The original's
  layout (latch, hit stubs, tail, half-step loop) needs the LABEL_48 code visited *before* the for's exit: a
  `while (1) { for (...) {...} tail; return; } LABEL_48:` does it through the dead exit test of the `while (1)`
  (folded later); `if (1)` works too, `for (;;)` has no dead test and does not. Simulating the RPO DFS on the
  ildump IL (`/tmp/claude-0/agents/obj8/bin/rpo.py`, jump targets first, then fall-through) reproduced the
  sinklog indices exactly and was what made the structure clear; see `docs/matching_quirks.md`
  ("A loop latch of the form `jcc top; jmp tail` only comes from loop rotation"). Dead ends logged in
  `/tmp/claude-0/agents/obj8/notes.md`: explicit-label goto loops (179), `for (;;)` + test at the top of the
  body (tail right after the latch, 182), `while (1)` + test at the top (double test, 433), do-while inside
  `if (t >= 1)` inside `while (1)` with/without an inverted else-if and an explicit `goto` (all 2, inverted).

## char.cpp round 7 (char7)
- `Char::CanStepToTile_54EF60`: **MATCH** (344 -> 0). Three things, all from the 9.6f shape (0x495BF0):
  (1) `bCanStep = true;` in each of the four leaves instead of the two x arms (the head merge then hoists it
  one level only, giving `cmp $0xFF,%cl; jne; cmp %cl,%al; mov 0x80(%esi),%eax; mov $1,%bl; jne`): 214;
  (2) explicit `return bCanStep;` at the end of leaves 2, 3 and 4 only, so leaf 1's tail is the cross-jump
  keeper that leaves 2/4 jump into and leaf 3's success path shares (every other return placement 180-240):
  60; leaf 3's second check back in `bCanStep = false; dir = up_1;` order: 2;
  (3) the `lea (%edi,%ebx)` operand order of the first x_diff sum: no `collision_offset` local, the division
  `gCharB4_WorldCollisionOffset_6FD8D8 / gFix16_Two_6FD9EC` written at each of the four uses as 9.6f does
  (VC6 CSEs it; the local changed the operand numbering of only the first sum): 0. Add_ref, operand orders,
  casts, declaration positions and step_x/step_y locals had no effect on that lea.
- `Char::UpdateWalking_54DDF0` (188, unchanged): the conveyor-add asymmetry (x adds Saved_X first, y adds field_50
  first) is created in the optimizer pass between boundaries 10765a2d and 10765a67 (opdump): the IL is symmetric
  before it. Swapping the DEFINE_GLOBAL order of Saved_Xpos/Ypos, `+=` orders, `ret1 = ret1 + ...`, `.mValue +=`,
  a combined `+= a + b`: identical code (188); a small probe TU gives the original's order for both, so it is
  the function context. The pAhead site: the original is `jne nonnull; xor bl; mov; jmp AIR; nonnull: and; test;
  mov; jne`, i.e. null arm first AND an unfolded `test %bl,%bl`; every spelling gives one or the other
  (ternary/if-else null first 188, non-null first or the GetBlockTypeAtCoord inline 198-204, u8 temp 691-705,
  `block_type = 0; if (pAhead)` 194).
- `Char::UpdateImmobilized_5520A0` (12): the site-1 reload is not a round-robin pick (a cursor probe in the sinking
  init case moves sites 2/3 but not it): it is the merge chain reload -> field_4 -> x (coloured eax). A separate
  block-local `Object*` for the reload is identical (12); direct re-reads hoist the sprite load (162).
- `Char::HandlePedCollision_548BD0` (16): `Ang16 angle = kAng180; angle += atan2()` at the type-5 site loads
  kAng180 early and inlines the Normalize loop (162); `angle.rValue = kAng180.rValue + ...; Normalize_406C20()`
  block-local 110; site-A spellings ((s16)/(s32) casts, +0, parens, s16 local, global first) all 16.

## Ped.cpp pass (agent ped7)
Scores are `quick_score.sh` lines (WIP_IMPLEMENTED emptied).
- `Ped::HandlePedHitByObject_45D000` 137 -> 49: in the hand-expanded `IsPedAThreat_Inline_465D00`, the MaxAbs
  compare written as 465D00 has it, with an assigned (not initialised) local: `Fix16 result; result =
  MaxAbsDistance_4614E0(x, y, pTargetPed->get_cam_x(), pTargetPed->get_cam_y()); if (result <= kFpOne)` merges the deref
  into the dying eax (`mov (%eax),%eax`) and fixes the rotation after it; then `u8 player_idx = ...get_idx_4219D0()`
  at the first IsRespect site too gives both spills with the original registers (53). The same for the two
  `ComputeShortestAngleDelta` compares in the switch: the function-scope `Ang16 angle` (which was declared but
  unused) assigned at both sites, `if (angle > kAng90)`: case 198 then matches including the cross-jumped
  `5 * mult` lea (49). Left: the bullet case is one round-robin pick ahead from its first load on (ralog: the
  cursor goes from eax to a pick of ecx with no logged pick in between, so eax is busy there: a constant live
  range coloured to eax, `@R k=100d prio=4 w=1 reg=1`). `damage_amplifier` as s32 (402) / u8 (51) / function
  scope (49), `amp * 10 * mult` operand order (49); permuter 1500 at 53: nothing.
- `Ped::IsThreatToSearchingPed_4661F0` 418 -> 372: `gTargetSearchMode_6787D7` defined in Char_Pool.cpp instead of
  Ped.cpp (extern-only in the TU gives the original's `xor eax,eax; mov al,[g]` switch head, 384; matched functions
  of both TUs are byte-identical before/after), plus the same `Fix16 result; result = MaxAbsDistance_4614E0(...)` form and a
  `u8 player_idx` getter local at the first IsRespect site (372). With `Fix16::MaxAbsDistance_42A6B0` instead of
  `MaxAbsDistance_4614E0` the budget here inlines it (476). Left: frame 0x50 vs 0x48 (the original keeps the two player_idx
  spills in separate slots 0x2C/0x30 and the MaxAbs return temp at the top of the frame), and the second IsRespect
  site's `test %al; jmp` tail merge.
- `Ped::UpdateMovementTowardsTarget_4672E0` (206, unchanged): 9.6f shows the waypoint Max as an lvalue ternary of two
  address-taken locals, `Fix16 a1; Fix16 a2; a1 = Abs(dist_1); a2 = Abs(dist_2); if ((a1 > a2 ? a1 : a2) < kFpHalf`,
  which gives the original's stores (a1 in distance's dead slot 0x24, a2 at 0x1C), the `lea/lea/mov (%eax),%eax`
  select and the same frame (the `Fix16 a1 = Abs()` init form packs a2 into the 2-byte atan2 return slot and grows
  the frame), but the score is 285 (dist block rotation, layout). The dead `mov type,%al` in the
  `distance >= kFpOne` arm is in 9.6f too (`mov 0x58(%esp),%al`); a nested `if (distance < kFpOne) ... else
  {bUnk1 = true}` alone doesn't produce it, a `switch (type) { default: }` there grows the frame (347). Layout: the
  RPO is C1, D, 54E, C0, 3A9, DIST, NULL, JOIN, TC, FINAL, EXIT (ildump); the original needs 54E after NULL (then
  dupB's first loop moves JOIN+TC up behind 3A9, which also gives its two epilogues). With the current graph no
  DFS order can finish 54E before NULL (54E is only reachable from the default case, explored after case 0's
  subtree); tried: `goto LINE_3D6` from the null arm, 54E placed between the null arm and the join, default case
  after case 0, 54E as then/else arm with its own type-check copy and break/return, per-path type-check copies
  (NULL's copy doesn't merge, scheduling differs): 285-408.

## misc7 pass (Oct 10): CreateRoadblock bEdge slot, STORE_CAR_INFO, HandleVocalStreamSwitching
Scores are `quick_score.sh` lines. No new match; the Police change is left out of the tree (188 > 138) but is the
right structure (see `/tmp/claude-0/agents/misc7/pol_best188.cpp` while it exists, recipe below).
- `PoliceRoadblock::CreateRoadblock_575FF0` (138; structure 28 -> 6, full 188 with the recipe): the one
  `movb $0,0x88(%esp)` (bEdge in the dead `orientation` parameter slot) before the `jne` comes from a
  **function-scope `u8 bEdge;` declared without an initialiser and assigned `bEdge = 0;` as the first statement of
  both arms** (probe `probe/p5.cpp` g6): FlowOpts head-merges the two stores of the same symbol above the `jcc`,
  and since bEdge's first reference is then after the parameter's last read it takes the parameter's slot. `u8
  bEdge = 0;` at the top stores before the read (own slot, police2's 370); per-arm `u8 bEdge = 0;` are different
  symbols and are not hoisted (two stores, police2's 286). The same for `tries` (`u8 tries;` + `tries = 0;` in both
  arms) gives the original's store order bEdge, tries (192 -> 188); `pCar = 0` in both arms: 192/194. A function-scope
  `u8 lane;` (already so) shares the slot with bEdge like the original (probe g9). With that, the x branch's second
  loop wants the y branch's form (PAVEMENT/FIELD as two identical bodies with `width++; bEdge = 1;`: 204 -> 192).
  Left (all slot order): the dword slots 0x24/0x28/0x2C (the original has the `(s32)width` temp of BOTH branches in
  0x24 ahead of the y switch temps at 0x28 and pCar/angle at 0x2C; ours has the switch temps at 0x24, pCar 0x28 and
  one width temp per branch at 0x2C/0x30), and the swapped temp slots in both rect sections (0x84/0x8C, 0x7C/0x88).
  A function-scope `u8 width` (323), a function-scope `s32 num_lanes = width` copy (1590), `y_bottom +
  (kFpHalf_6FEBF4 - kFpOne64th_6FEDA0)` / `kFpHalf_6FEBF4 + y_bottom` in the x branch (373): worse.
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180` (80): 9.6f 0x4790F0 is the counterpart (`has_car_403B80` /
  `get_car_416B60`, `gStoredCar`/`gStoredCarId` = 0x6644B0/0x6644B4). Written in that shape (pCar local: 140;
  getters + reload: 80; `pChar->get_car()` as the else `this`: 112), an explicit `s32 stored_id` local (80, identical
  code), `gStoredCarId == gStoredCar->field_6C` (80). `MissionCleanUp_502DC0` (matched) loads `gStoredCarId` into a
  register for the same compare because its field operand is an IL temp; here it is the CSE'd kind-3 temp, so the
  global stays a memory operand: the original's `mov gStoredCarId,%eax` needs the field value not to be a shared
  temp, which the `!=`/`==` pair makes it. Not solved.
- `sound_obj::HandleVocalStreamSwitching_57DF10` (108): dupB's "move forward target" rule explains the original's
  layout from ONE station block after `if (eq) { if (!changed) { Update; return; } } else if (!bFast) { mode;
  return; }` (the station head up to the PlayVocal then-arm's `jmp` is moved up behind the `!changed` test), so the
  single-station source is right and only the cross-jump directions differ (312). With a patched C2 (cjrev/cjrank,
  `Scripts/flowopt/patch_c2.py --rev 4:4` / `--rank`) forcing A's returns to the head of the exit list: 280/240, so
  the exit-list order alone is not it. A as the else arm (408), A without returns + the rest in an else (294), a
  trailing `return;` (294): no.

## char.cpp round 8 (char8)
- `Char::HandleCarImpact_5538A0`: **MATCH** (404 -> 0). The whole diff (zero constant in ebx, pCar in
  ebp, the 3a/3b `ChangeNextPedState2` tails merged) came from the 3b block: in the original tanVec is
  loaded into a register right after `PedTypeIs(player_2)`, before `test %al,%al`, so its split piece
  covers the Kill arm too. That is `if (PedTypeIs(player_2) && uni_num != 2) { if (lying) { Kill; return; }
  ... } else { Kill; } EmitBloodBurst(..., tanVec);` with one blood burst after the if/else (the last
  else already had that shape), not a copy in each arm. The 3b piece then takes ebp (edi holds
  -kFpPoint1), pCar gets ebx and the zero constant has no register left.
- `Char::UpdateFleeOrRunning_5504F0` 262 -> 86: `v71/v77/v70 = 0` before `gCharB4_GradientSlopeBelow_6FDB54 = 0` (store order, 252);
  the permuter's `field_58_flags ^= (field_58_flags ^ (u8)(cond && cond)) & 1` without the `u8 v9`
  local (32-bit mov/xor, sizes match from 0x282 on, 88); the second `PolarToCartesian` takes `v73` like
  the first (logic fix, 86). Left: v77's slot, get_block's Y/X loads ahead of `push zpos`, the
  xor/and/xor bit insert (every s32 form puts v9 in edx with a copy into ebp; a probe TU reproduces it),
  kFP16One's register at HasBlockAnyArrows, MaxAbs diff_x/diff_y and x_u8/x_tile slots. Tried without
  effect: v77 init forms, x_int/y_int locals (zpos then loses eax), shared z_below, local MaxAbs copies.
- `Char::HandleGenericCollision_54A530` (267, unchanged): the original's jump-over block is `test al;
  jne X; test pChar; jne A; DoJump; A:` with `X: cmp $3,8(%esi); jmp` to that jne placed after the
  Jumping_15 ret, and the cond-false `!bNoJump` re-test placed just before the else block. Two DoJump
  sites (either arm order), ternary, swapped if/else, flat `&& !bNoJump`, A duplicated into the cond arm,
  pChar-arm statement order and declaration orders are all worse (367-573) or equal.

## char.cpp pass (Oct 10, agent char9)
Scores are `quick_score.sh` lines (NO_PCH=1, WIP_IMPLEMENTED emptied).
- `Char::HandlePedCollision_548BD0` 16 -> **0 (MATCH)**. The two "operand order" spots were never an operand
  order problem: the original calls `Normalize_406C20` out of line at the first three `atan2 + kAng180` sites
  and inlines it at the last two because the inline *budget* runs out (`budget / sites_left`), and our
  `Ang16(a.rValue + b.rValue).Normalized_406C20()` spelling of that cut-off made different IL at site 3.
  Writing every site as plain `atan2(..) + kAng180_6FD936` and restoring the 9.6f getters (0x494280 calls
  `GetPedType_420B70`, `get_ped_state_1_48A4C0` x2, `is_player_41B0A0` x3, `Is_occupation_elvis_433C90`,
  `get_occupation_403980`, `get_id` x4, `GetInternalObjective_403A90` x6, `compound_add_41FA70` x2, and
  two Ped helpers 0x493040/0x493000 for the collided-char blocks, now file-local static inlines
  `CollideWithElvis_493040` / `CollideWithPed_493000`) adds enough free sites that
  `Scripts/inline_budget/inlsim.py` predicts exactly sites 1-3 OOL / 4-5 inline, and the build matches.
  Lesson: when the original calls a `Normalize`/ctor copy out of line in a function whose 9.6f version is
  full of getter calls, count the getters as free sites before trying spellings. Side finding, for the
  record: an unused `Ang16 dummy;` anywhere in the old version flipped the `mov (%eax)`/`mov kAng180` order at
  one of the other sites with period 4 in the number of dummies (opdump: the swap happens between
  boundaries 10765a2d and 10765a67), so that order also depends on symbol allocation, not only on kind.
- `Char::UpdateImmobilized_5520A0` (12, unchanged): the final-boundary opdump shows our reload
  `field_184_pObj2C = field_7C_pPed->field_184_pObj2C` is the coloured local (eax) while the target's `edx` is
  consistent with a plain round-robin pick (cursor at edx after the ped-pointer pick) that is *not* merged
  with the dying ped pointer. Direct re-reads in the set_xyz arguments make it a temp but merge it
  (`mov 0x184(%ecx),%ecx`, 18-32) and evaluate the sprite `this` after `field_4` (the target has
  reload, sprite, field_4); `if (ok) {...} else {Kill}` layouts (kill block after the reload in IL order):
  12/18/162. Permuter 800 with --calling-conventions --auto-method-aliases: 12.

## Car / CarAI near-miss pass (Oct 11, car8)
- `CarManager::SpawnCarOnRoadNetwork_4458B0` (2, unchanged): the `lea` operand order does flip when `ground_z` is a
  *reference parameter of an inlined helper* bound directly to the `FindGroundZForCoord_4E5B60(x, y)` call result
  (`static inline ... (Fix16_Rect& rect, Fix16 x, Fix16 y, Fix16& z, ...)` with the `z - one`/`z + one`/SpawnCar
  uses inside: the ranked operand becomes the call's hidden-return temp, `lea (%eax,%ecx)`). A by-value `Fix16 z`
  parameter, a `const Fix16&` or `Fix16&` local bound to the call, and a `RefZ(Fix16& z) { return z; }` wrapper do
  not (the local/pointer stays). But any helper that also keeps the call order (FindGroundZ before get_car_info)
  has to hold get_car_info, SwapIf3or4, the rect and SpawnCar: its nested inline budget is 2890/10 = 289
  (`inl.sh`), so SetRect/operators go out of line (494-758), and with a site-free loop tail (mValue arithmetic,
  only an experiment) the frame grows by 8-12 bytes and route_idx/dir swap registers (402-478). `s32 ground_z =
  call().mValue` + `Fix16(ground_z, 0)` uses, `Fix16 ground_z; ground_z = call();`, `const Fix16 ground_z` with
  `Fix16(ground_z)` copies: 254/254/2. A user copy ctor on Fix16 (mirror-header experiment): 945.
  9.6f (0x428540) has the same shape as the bus (0x427D60) here, so the 9.6f asm doesn't say what the helper is.
- `CarAI::DetectCarAhead_44D1D0` (16, unchanged): `arrow_idx + 1` takes `ecx` and `arrow_count - 1` `eax`
  whatever the spelling: `next > last` 18, `field_2F = arrow_count - 1` in the body 84 (VC6 then CSEs the count
  load into ecx with a `dl` copy; the idx piece gets eax, so whichever of the two is coloured first gets ecx),
  if/else stores 82, compare on `(u8)field_2F` 16/84, `next_idx++`/`last_idx--` 16, either local defined before
  the flag/2D/2E stores 82, both before 22, `s8 arrow_idx` 16, a separate `u8`/`char_type` copy of arrow_idx made
  right after the CountConsecutiveArrowBlocks call for the tail (its own stack slot, so not a split piece) 16, an
  extra `field_2E = 0` in the body 76. Permuter 800 with the new passes: only the known 12 (store after the if).
  9.6f (0x42C8B0) also has next in `al`, last in `cl`, loads count first.

## Permuter sweep 2 (Oct 11, remove_stmt off)
- `PoliceRoadblock::CreateRoadblock_575FF0`: 138 -> 122 (y_bottom/zpos declared at the top).
- `Ped::IsThreatToSearchingPed_4661F0`: 372 -> 294 (merged player-only condition, camera pick as a
  ternary, field load orders, sx/dx declared at the top).
- `sound_obj::HandleCarDoorSounds_4182E0`: 286 -> 76 only with `u8 displacement =
  RandomDisplacement_41A650(...)`, which truncates a signed value (not applied). Hint: the original
  treats the displacement as a byte somewhere; check the asm around the rate add.
- `SCRCMD_STORE_CAR_INFO_509180`: 80 -> 58 only with a `(u8)` pointer test (not applied).
- No change in 25 min each: 53F4C0 (66), 4E6660 (4), 4E8370 (8), 5520A0 (12).

## Agent types1 (Oct 11): types/9.6f pass on HandleCarDoorSounds, STORE_CAR_INFO

- `sound_obj::HandleCarDoorSounds_4182E0` 286 -> 88 (kept). It DOES have a 9.6f counterpart: `sub_4143B0`
  (0x3C8 bytes; `docs/inlines_96f.md` lists it as the 10.5 dispatcher's pair by mistake). Its shape: `model =
  pCar->GetCarInfoIdx_411940()`, `IsStartingToOpen/Close` as out-of-line `sub_411870/sub_411890` (`lea 0xC(%ecx,%edi)`
  as `this`), the distances are `(Fix16(15) / Fix16(2)) * (Fix16(15) / Fix16(2))` and `Fix16(15) / Fix16(2)` with
  9.6f's 14-bit Fix16 (= 0xE1000 / 0x1E000 raw, the same raw values 10.5 keeps), `field_1C = 3/5` if-converted by VC7
  (`sete; lea 3(%eax,%eax)`), and the rate calls in the same order as 10.5 (open: get_samp, Random, GetPlay with the
  Random result spilled to the stack; close: get_samp, GetPlay, Random(field_14) with the GetPlay result in a register).
  What moved the score: the close block written as `field_14 = get_samp(..); field_3C = 0; field_20 = Random(field_14)
  + GetPlay(field_14)` (no `samp_idx`/`rate` locals, forwarded `push %eax` + 0x44 reload as the original), the open
  block's `GetPlay(field_14)` (reload) instead of `GetPlay(samp)` (286 -> 94), `pCar` declared after the two flags
  (-> 88). Left: the open block's `samp` is in `edi` and `displacement` spilled in the original; ours has
  `displacement` in `edi`, and the round-robin picks in the close block follow from it. Priolog: the zero constant
  gets prio -12 with `s32 displacement` + a named `samp` (two named locals in the busy tail block, N=20) and is
  folded to immediates; any form that removes a colour candidate there (`u8`/`s16 displacement`, a ternary in one
  block, `GetPlay(field_14)` instead of `GetPlay(samp)`) gives it prio 11..86 and the original's ebx/ebp/edi. VC6
  evaluates `GetPlay(..) + Random(..)` and `Random(..) + GetPlay(..)` both GetPlay-first (the global `this` operand
  goes first), so the open block's Random-first order needs a statement (a named local) and that local is what gets
  the register the original spills. Not found: a dword form of that local that stays in memory.
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180` (80, unchanged). `CanAllocateCarOfKindWithSpare_446870(u32)` (param type, header) does not
  split the shared 8 constant (constants are keyed by value: 80). Priolog on the permuter's `(u8)gStoredCar` 58:
  the constant `4` is coloured at prio -25 in both forms; in the base it gets ebx and is folded to immediates, in
  the (u8) form it gets edi and is used. So a constant whose register would be the only use of ebx (an extra
  push/pop) is folded; the original's order zero(esi) > 4(edi) > pParam2(ebx) needs both constants above pParam2
  (7), i.e. a smaller live-through penalty for `4` (it is live through ~15 blocks, N 1-5 each).

## Agent map8 (Oct 11): deeper causes on map_0x370 near misses

- `Map_0x370::AdvanceAlongRailway_4E6660` (4, unchanged): 9.6f `sub_467110` is the real counterpart (9 `SnapZToRailway_4E65A0`, 16 `MovePosAlongDirection_4E5D10`,
  4 `HasGreenArrow`, 4 `GetArrowDir`, 6 `>=`, 4 `>`, 3 `!=`, 1 `<`) and already has our shape, including
  `pPrev = pBlock` after `SnapZToRailway_4E65A0(x, y, &z, 1, 1)` and the `pNext` null checks. opdump: all 22 `1`s are one CSE
  constant temp; priolog shows one coloured piece (ebx, prio -8/-15) referenced only at the top, live through
  everything, and the later uses become immediates in the local pass. With the copy after the call (48): a dead
  duplicate copy before the call, `pOld = pBlock` before + `pPrev = pOld` after (propagated), `bTurned = 0` after the
  first call (52), `pPrev` declared at the top or inside the loop, a shared `Fix16` for `to_centre`/`to_edge`, the
  loop's `to_edge` at function scope: all 48.
- `Map_0x370::CloneColumnWithoutBlock_4E8370` (8, unchanged): the hoisted form's wrong allocation comes from an uncoloured range that
  can only use `ecx` (priolog ecx score 100 x prio: 14xx hoisted, 6xx with a single `field_360 +=` tail after the
  if/else (292), 2xx with an `s8` first-loop counter): it pushes the `this` reload piece and `column_idx` off
  ecx/eax. When the penalty is <= 3 or gone the whole top matches (column_idx eax, offset ecx, this spilled late,
  `mov 0x20(%esp),%al; test`); the permuter (800 on the tail form) gets that only by moving the last sub-arm's
  zero store before its loop (108-116, wrong order) or an `s8` counter (198). The range is most likely the zero
  constant's first piece (the `xor %ecx,%ecx; mov 1(%esi),%cl` idiom). No effect on the tail form: declaration
  orders, `pNew` with init, `else` around the in-place part, split range test (328), `+=` in 2/5 arms (310/323),
  const/pointer locals in the first loop, casts of the second-loop bound, function-scope `i`, `do_drop != 0`.

## Agent cheap1 (DetectCarAhead_44D1D0, EmitFlameStreamSegment_53F4C0)

Both functions scored unchanged: 44D1D0 16 -> 16, 53F4C0 66 -> 66 (`NO_PCH=1 quick_score.sh`, which the verifier matches).
No source change kept. Nothing matched.

`CarAI::DetectCarAhead_44D1D0` (16), tried this round, all 16 or worse:
- Permuter, ~200 compiles, passes swap_logical, do_while, noop_node, invert_if, cond_split, goto_exit,
  tail_return, switch_dup, remove_stmt off: no candidate below 16.
- Tail block rewrites: `arrow_idx++` then `next_idx = arrow_idx` (16, same as before), `arrow_idx++` used
  directly (102), `last_idx` declared first (16), `if (next_idx > last_idx)` (18), `last - next < 0` (96),
  ternary `(last < next) ? last : next` (76), a `u8 end_idx` local (72), if/else with both stores (82).
- Target has `al = arrow_idx + 1`, `cl = arrow_count - 1`; ours is the other way round. Nothing above flips it.

`ParticleManager::EmitFlameStreamSegment_53F4C0` (66), tried this round:
- Permuter, ~100 compiles, same passes: no candidate below 66. Stalled after about 100 compiles.
- Declaration changes: `Fix16_Point vel;` plus two `Fix16(0)` stores (185, worse); `Ang16 angle;` at the top of
  the block (66, no change); `Fix16 vec_x/vec_y` moved to the block top (66); `point_velocity` at the top (179);
  `point_velocity` at the top with its inner declaration removed (70).
- Remaining diffs: the EH state (target starts `movl $4`, ours `$3`), extra `movb $N` EH-state stores in ours
  inside the car branch, and the frame (0x4C vs 0x34). 9.6f 0x48D4E0 builds `Ang16` and the `Fix16` temporaries
  through `lea`/`call 0x401af0` on the stack, which is a different shape from ours. Not rewritten.

## Agent near9 (Oct 11): 4458B0 lea rank, Char::UpdateFleeOrRunning_5504F0 slots
- `CarManager::SpawnCarOnRoadNetwork_4458B0` (2, unchanged). Checked the slot story: `ground_z` is the hidden-return
  slot in both (0x20, no copy), so only the add's operand rank differs. New data points, all 2 unless noted:
  removing the junction prologue / the AI tail / CancelRoute / the `field_28` store (E1-E5, 250-718, lea
  unchanged) shows the rank is not a context effect of the car-only code. `Fix16* p = &Find...()` with `*p` uses
  (220) does flip the lea (`mov (%ebx),%eax; lea (%eax,%ecx)`) but keeps the pointer in ebx + a spill; the
  declare-then-assign forms (`Fix16 ground_z; ground_z = ...` at block, loop or function scope: all 254) put
  ground_z in edi and the $T in memory. `Fix16(call())`, `Fix16(call().mValue, 0)`, `Fix16&` local, a by-value
  `Fix16 range` helper param and a `Fix16 one = kFP16One` local all copy-propagate (2). The budget of car8's
  `Fix16& z` helper is hopeless: `inlsim --scan` wants the caller +1476 nodes; the helper sits with 9 sites
  left (8 free: the step `+=`s and the bounds compares), so the nested budget is 2440/9. Permuter 1200 with
  the new passes and --auto-method-aliases: 2. 9.6f car (0x428540) and bus (0x427D60) spawn blocks are
  instruction-identical apart from frame slots, so no helper existed; the rank difference is still unexplained.
- `Char::UpdateFleeOrRunning_5504F0` 86 -> **50** (kept): the original's `x_u8`/`y_u8` slots (0x24/0x20) are shared
  with the collision block's `x_tile`/`y_tile` and have 4 refs, which is what puts them below `v77` (3 refs,
  0x28) in the slot list. One pair of `u8 x_u8, y_u8` at function scope, assigned at both sites, gives the
  original's frame (all slot diffs gone). Findings for the rest, with the diff now purely register/order:
  - get_block: 9.6f (0x49B0D0) calls `to_int` three times before `get_block` in each arm, i.e. two
    `pBlock = get_block(X.ToInt(), Y.ToInt(), Z.ToInt() [- 1])` calls, one per arm of the `b0 == false &&
    frac == 0 && z > 0` if/else, tail-merged by VC6 exactly like the original (no `zpos` local). With it the
    get_block section matches (Z1 spec), but the score goes to 195 because the bit insert below is then
    1 byte off and every jump shifts; keep it in mind once the insert is solved.
  - the `b0` insert: the original is `mov $1,%ecx / xor %ecx,%ecx; mov 0x58(%esi),%edx; xor %edx,%ecx; and $1,%ecx;
    xor %edx,%ecx; mov %ecx,0x58(%esi)` = the FE's int-source bitfield insert `((v ^ f) & 1) ^ f` with v FIRST.
    The natural `field_58_flags_bf.b0 = (s & 0xFC) != 0 && (s & 0xFC) != 0xFC` gives the same insert with
    v second (`mov %ecx,%ebp; xor %edx,%ebp; ...`, a copy, 2 bytes longer; `54DDF0`'s original has exactly
    this copy form). opdump: both operands are kind-3 temps (v = the `&&` $T stored in two blocks, f = the
    CSE'd load) and f sorts first; with `(cond) == 1` (75) the `sete` result is a kind-1 reg temp and sorts
    first with no copy, but costs cmp/sete and frees edi/ebp's constants. Narrow sources (`(u8)`, `(bool)`,
    `(s8)`, `(s32)(u8)`) switch the FE to the and/and/or insert (88). No-op spellings (`!= 0`, `> 0`, `!!`,
    `| 0`, `^ 0`, `+ 0`, `* 1`, `>> 0`, `<< 0`, `& 0xFF`, `% 2`, `? true : false`, `? 1 : 0`, `(u32)`, `(s16)`,
    `(u16)`, `get_slope_bits()` helpers, `!(a == 0 || b == 0xFC)`) all fold back to the $T (197-308).
    Needed: an int-typed, instruction-free way to make v a kind-1 temp, or the flags load a kind-4 symbol.
  - HasBlockAnyArrows (two arms): only `kFP16One`'s register (edx vs our ecx) differs; the original loads
    `gMap` into ecx before the `sub`, so its `this` must be live across the `(Z - one)` evaluation.
  Permuter 900 on the kept source (swap_logical, invert_if, cond_split, switch_dup, tail_return, reorder_saves, named_op,
  noop_node, temp_for_expr, --auto-method-aliases): no improvement over 50.

## Agent cheap2 (Char::HandleGenericCollision_54A530)
Start 267, final 267 (no change kept), not matched. `NO_PCH=1 quick_score.sh` line.
- Permuter (swap_logical, do_while, noop_node, invert_if, cond_split, goto_exit, tail_return, switch_dup,
  reorder_saves), 42 compiles: no improvement. Each compile recompiles all of char.cpp, so it is slow
  (about 1 compile per 30 s under load).
- Random order of the nine top-of-function declarations, 150 orders: all 267, so the declaration order has no effect.
- Moved to function scope: `half_w`/`half_h` 494, `Fix16 xpos`/`ypos` declared first 281, `step_x`/`step_y` 267
  (no change), `corner_ang`/`hit_ang` swapped 267 (no change).
- `pSprt = pObj->field_4` moved after the half-size locals 506; `target_y` initialised late 1507;
  `u8 side` declared at the first use 287.
- Nothing kept. The diff starts at the frame layout (xpos at 0x24 in the original, 0x28 here), then the
  jump-over block order and the `bNoJump` re-test placement, which the 54A530 entry above already covers.

## Agent near10: `SetGamma_5D9910` (8) and `TextureCache::ReadTextures_5B92E0` (78)

Both are maintainer decisions, re-confirmed rather than retried: each scores 0 the moment the kept code goes
(the commented `gErrorLog_67C530.Write_4D9620` call, the `if (i > 992) return;` guard) and nothing else is
wrong, so no type, structure, inline or scheduling work applies. Left unchanged. New facts for whoever decides:
- `SetGamma`: the assumed crash cause, writing to a never-opened classic `ofstream`, does not reproduce with the
  VC6 CRT: a `/ML` test exe with a default-constructed `ErrorLog`-like global (`ofstream` member, `<< msg <<
  endl << flush`) runs fine under wine, the stream just sets failbit (6). The original constructs both logs in
  static initializers that the decomp lacks: `0x4A06E0` `ErrorLog gErrorLog_67CF58("test\\error.log", 1)` and
  `0x4A0730` `ErrorLog gErrorLog_67C530("test\\warning.log", 1)` (dtor thunks `0x4A0710`/`log_4A0760`);
  `error.cpp` only default-constructs them (`DEFINE_GLOBAL` cannot pass ctor args). Other matched callers of
  `Write_4D9620` on the same objects (`RouteFinder`, `InputRecorder`, `ExitGameCallback_4DB0D0`) are not hit at
  boot, which is the only difference from `SetGamma` (called from the gamma counter loop while
  `counter_706C4C > 0`). The crash therefore needs a real repro in `decomp_main.exe` before the call goes back.
- `ReadTextures`: the guard cannot move: `get_tile_4C2EB0` is an inline used by matched code,
  `pgbh_RegisterTexture` is a DLL function pointer and `load_tiles_5AADF0` (the `Aligned_malloc_4FE510` of
  `tile_chunk_len`) is matched, so padding the tile buffer to 1024 tiles would break a match.

## Agent cheap3 (SetupMenuStringsOptionsElements_4B0220)
- Start 254, final 158 (NO_PCH=1 quick_score). Not matched.
- Permuter (default passes, 1500 compiles, -j 2): best 158. Its candidates were mostly independent
  store reorders plus `s16 & v38` / `const u16 &` / extra temporaries. Checking one change at a time, the
  whole gain comes from `s16 v38 = field_120_selected_font;` (page 6). Making it a reference alias
  (`s16 & v38`) or reading `field_120_selected_font` directly at its two uses both give 158. The store
  reorders and the `'j' != x` operand swap change nothing alone. Behaviour is unchanged: no write to
  `field_120` in this function, and `GetCenteredXPos_4B0190` and `Find_5B5F90` do not write it.
- The remaining diff is register rotation of the constants (`0x17C`, `0x136`, `0x1CC`, `0x186`) and of
  the `lea`/`push` pairs around `wcsncpy` calls, plus the read at `0x4860(%esi)` (the element 7 font, page 7
  line `GetCenteredXPos(... elements_array[7].field_6A_font_type ...)`), which the candidate reads from another
  address. Not chased further.

## Agent near11 (Oct 11): HandleSpriteZCollision_5238B0 (MATCH), AdvanceAlongRailwayChecked_4E7190 slots and registers

- `Object::HandleSpriteZCollision_5238B0` 146 -> **0 (MATCH)**. The landing code (`field_50 == 1` /
  `== 4` / bounce) is not reached by a `goto LABEL_10` from the non-slope arm: it follows the whole
  slope/non-slope if-else behind a flag, `bool bLanded = false; ... if (bLanded) { ... }`, set on the three
  landing paths. VC6 threads the flag test away on every predecessor (the flag leaves no trace), and the CFG
  this gives at RPO time is the only one that puts the `!= 1` arms after the non-slope `bAirborne = 1` block
  and right before CheckSpriteMovementRegion: with a goto, the jump-target-first DFS reaches the landing code
  through the non-slope `jl` and lays it out after X (ours), and no source position of the code changes that
  (a CFG argument, see `docs/matching_quirks.md`). The flag form also leaves the then-arm with `mov %al,(%ecx)`
  (so it does not cross-jump into X) and lets the two `bAirborne = 1` copies merge into 0x1DB.
- `Map_0x370::AdvanceAlongRailwayChecked_4E7190` 160 -> 92 (full build 3388/3388 with the Object_5C change, map change checked with
  quick_score only). (1) `pBefore` is `pPrev`, and the else branch writes `pPrev = pBlock` in both arms of
  `if (dist >= kFpOne)`: FlowOpts head-merges the two stores into the one between `cmp` and `jl` that the
  original has, but the frame pass runs first and counts both, so pPrev's slot (shared with the three
  block-scoped `tmp` out-params) gets 6 refs and is created before `last_x`/`last_y` (5): tmp F+0x20, last_x
  F+0x24, last_y F+0x28 as in the original (160 -> 124). (2) The ebx/ebp swap of dist, to_edge, pPrev and the
  kFpOne CSE temps is a colour-order effect: the loop's `to_edge` (prio 120) was coloured after the two kind-3
  kFpOne CSE temps of the neighbour lookups (132), which take ebx because ebp is new_direction's; moving
  `bTurned = 1` up into to_edge's block (the permuter's find; N + 2 there, to_edge 144) colours to_edge first
  (ebp) and dist lands in ebx (124 -> 98, 92 with the second switch in right, left, down, up order and
  `pPrev = pBlock` first in the green branch). The original has the store after the re-lookup, so the real
  cause of its order is still open: `&last_z` as the GetRailwayZBelowCoord out-param gives the same order
  (last_z no longer a candidate, the lookup blocks lose a range, temps 116; permuter 34) but the wrong slot
  (the original's `found_z` sits in the dead `dist` parameter slot, as ours does); `s32 bTurned`, a Fix16_Point
  or array for last_x/y/z, a dead extra `bTurned = 1`, function-scope `to_edge`/`new_direction`, and the
  `dist` update forms all do not. Left: KeepDir's temp `d` takes eax (affinity -2 from the call result vs -1
  from the copy to new_direction) where the original coalesces it into ebp; the `bTurned = 1` position. All
  24 case orders of each direction switch swept on the final form. The byte-penalty mechanism from map2's
  note: a byte-sized colour candidate (bTurned's webs) adds ~400 per web plus 400 for the byte temps to the
  ebx score of every conflicting range; `s=` only shows costs for registers the range may use.

## Agent cheap4

- `Frontend::ChangeMenuPage_4B3170` (start 353, final 353, no change kept, not matched). Permuter run with
  swap_logical, do_while, noop_node, invert_if, cond_split, goto_exit, tail_return, switch_dup (about 570
  iterations, no candidate below 353). Tried by hand, all 353 or worse: reversed switch case order (the
  case blocks already sit at the same addresses as the original, so the block order is fine); the three
  save-slot assignments in the other statement orders (359); `s32` / `u32` / `u16` for `playerSlotSetting`
  and an explicit `(char_type)` or `& 0xFF` on the SetPlySlotIdx argument (the target's `mov %al,%cl; push
  %ecx` is not produced from any of them: VC6 pushes `%eax` for a truncating argument); `pStats` declared
  later (363); `pPage` at function scope (508) or removed (626); `pCurPage` removed (405); `game_mode`,
  `player`, `i`, `opponent_idx`, `user_idx`, `bonus_stage_idx` retyped (468 to 760, worse).
- Frame size is 0x108 in ours too (the normalised `stable_name_808` in the diff is a stable-name artefact, not a
  frame difference). The register and slot differences are the pair swaps `0x2A/0x2B` (saved_main_stage vs
  saved_is_bonus), `0x14/0x18` (pStats and the `main_stage_idx` byte), and the `dx/ax/cx` rotation in the
  multiplayer case bodies; the address shifts after them are 2-byte size differences from `mov %al,%cl`.
- Slot order: with equal refs and size (the two save bytes, both 2 refs) the stack-slot list did not follow
  declaration or statement order in any variant tried. Reading the frame rule alone did not explain it; the
  `slotlog` build writes into `build_vc6/x87_c2/`, so it was not run (rule: no writes to build_vc6).

## Agent cheap5 (IsMoveOntoSlopeTileBlocked_4E0130)

Start 442, final 442, not matched, no change kept. Most of the diff is a y/z register swap: priolog gives
z prio 80 (edi), y 78 (ebp), x 72 (ebx), while the original has y in edi and z in ebp. Extra z references
raise z's priority (wrong way), and no behaviour-preserving edit tried raised y's. The first pBlock use
also reloads from 0x24(%esp) instead of using eax. Tried: `else if (z >= 1)` (442), hoisted `z - 1`
local (442), moving the field_36E store (446), hoisted zUp/zDown locals (1014-2200). Queued for a
permuter sweep.

## Agent near12 (Ped.cpp: UpdateMovementTowardsTarget_4672E0, StartCrossingRoad_45E4A0)

Both matched (NO_PCH quick_score 0, checked with the whole Ped.cpp object: no other function changes).
Files changed: `Source/Ped.cpp` only (no header edits).

- `Ped::UpdateMovementTowardsTarget_4672E0` 206 -> 0, all five gotos removed. In order: (1) `goto LINE_54E`
  from the default case -> `bNextPoint = true` and `if (bNextPoint) { 54E code; bUnk2 = true; }` after the
  switch, `goto LINE_3D9` from the dist/54E blocks -> `bUnk2 = true` (206 -> 84: the 54E block now follows the
  null block, since the flag test is first reached through case 0's null arm). (2) The Max as
  `Fix16 a1; Fix16 a2; a1 = Abs(dist_1); a2 = Abs(dist_2); if (Fix16::Max(a1, a2) < kFpHalf` (84 -> 70; the
  ternary form gives the select but one extra pick, 206; `Max_41E130`/`Fix16 result = ...` forms 84-108).
  (3) The dead `mov 0x28(%esp),%al` in the `distance >= kFpOne` arm is a
  `switch (type) { case 3: case 4: bUnk1 = true; break; default: bUnk1 = true; break; }` (70 -> 38); every
  other dead use of `type` is folded. (4) The exit-in-the-middle layout: `if (bUnk2) { type check }` after the
  top-level if/else, whose else only sets `bGiveUp = true`, `else if (!bUnk1) { bGiveUp = true; }` with the
  rest of the then arm under `if (!bGiveUp)`, and `if (bGiveUp) { flee }` after the if/else (38 -> 0). A
  `goto fail;` into a label in the else arm also gives 0 (`fail:` as shared failure block), the flag was
  kept. `return;` in the else (38), the type check inside the then arm (38), the flee code as an out-of-line
  else arm `else if (bUnk1) {...} else {...}` (155-163) don't work. (5) `goto LINE_3A9` -> the flee code
  written out in the default case (cross-jumped as in the original), `goto LINE_38E` -> `bUseCurrentPath`.
- `Ped::StartCrossingRoad_45E4A0` 414 -> 0. `u8 z = ToInt()` with `z - 1` passed at each of the four lookups
  (414 -> 98: per-lookup conversion temps instead of one `(int)z` in ebp), `u8 y` instead of `s32 y`
  (98 -> 46), four named `s16 max_*` locals at function scope assigned `2` before each `get_int_4F7AE0`
  (46 -> 0: four unshared `movl $2` slots, frame 0x2C). The gotos became `do { ... break; } while (0)`
  (an else-if chain with comma expressions also gives 0). Dead ends: `const u8&` helper params (414),
  `s8` locals (414-588), an inline rng wrapper (424), a local `off` in `get_block_42A850` (362, wrong shape),
  comma/else-if chains alone (46: statement scope does not change the temp slots). Permuter runs from the
  414 base found only 408.

## Agent cheap6 (MeleeAttackStateMachine_46B670, 56 -> 2)

- `Ped::MeleeAttackStateMachine_46B670` 56 -> 2 (NO_PCH=1 and PCH both 2). Still WIP: the 2 is the scorer's COMDAT
  penalty for `Max_41E130` (ours calls it from the inlined `MaxAbsDistance_42A6B0`, the original's out-of-line
  call is `Max_44E540`, same body). Per the Max_41E130 note above, the build verifier accepts that name, so the
  function should flip to MATCH after a full `build.py` run (not run here: build_vc6 is shared).
- Two changes, both in `Source/Ped.cpp` only:
  1. The early `field_226 = field_25C == punch ? 2 : 1` (dead-target branch) is `if (field_25C != punch) { field_226 = 1; return; } field_226 = 2; return;`.
     The `2` arm falls into the shared epilogue and the `1` arm keeps its own copy, as in the original (0x69C / 0x4BD).
     The if/else-with-one-return form (454) and the early `== punch` return form (454) both moved every block; the
     `!=`-first early return is the one that keeps the layout.
  2. The hurt block of the `animframe == 0` branch nests the mugger test under `PedTypeIs_45EDE0(player)`, with the
     `field_240 != criminal` check written out in both the player branch's else and the non-player else. VC6 then keeps
     the original's two copies of that check (`je 331` / `jne 337`), and the `mov 0x240(%esi),%eax; cmp %edi,%eax`
     load-compare of the first copy comes out right.
- Rejected (all scored worse or equal): `mov $1` / bitfield read variants for `!IsActive_433B40()` (56, no change);
  swapping `&&` operands in the mugger test (58, the load order changes); a `s32` local for `field_240` in that
  block (178).
- Tip: an offset-level comparison is easier than the score lines: disassemble the original
  with its byte offsets (10.5.exe, PE RVA to file offset) and the candidate's COFF function with the same decoder
  (iced_x86), then diff instruction text with the jump targets and globals normalised. A 2-byte offset slip before a
  jump is what made the early-return variant look like 92 lines of diff.

## Agent cheap7: sound_obj::HandleVocalStreamSwitching_57DF10 (108, unchanged)

- Start 108, final 108 (no source change kept). Not matched.
- Original layout (from the target bytes with offsets): one station head at 0x139 (`cmp $5,dl`, GetPos,
  Close, bFast, ternary PlayVocal, `jmp 0x25e`). It is reached by the fallthrough of `== && changed` and by
  `jne 0x139` from the `!=` path. The mode block (0x1ae..0x256) sits between the head and the 101-arm
  (0x25c, `push 0x65`), which falls into the join 0x25e. Length<=0 closes share the tails 0x2f0/0x2f7.
  The `!changed` Update jumps into the middle of block A's SetVocalPos tail (`je 0x104`).
- Our 108 shape has two full station copies (`== && changed` at 0x13d, `!= && bFast` at 0x28a). Their
  tails merge from 0x333 on, but the heads and the ternary arms do not, so the diff is the duplicated head.
- Single-station shapes (one station block, the CFG of the original) all score worse:
  `if (==) { if (!changed) {Update; return;} } else if (!bFast) {mode; return;} STATION` 312;
  the same with the first block as `if (length > 0) {...} else Close; return;` 294; the bool flags
  `bMode` / `bDone` tested after the chain 312 each; `if (!=) {if (!bFast) MODE} else {if (!changed) U}` 306;
  `if (eq && !changed) U; if (neq && !bFast) MODE` 372; `if (!changed) { if (eq) U; else MODE }` 640.
  In these the `!changed` Update return is not cross-jumped into A's SetVocalPos tail (A's Update call and
  the early Update stay two copies), which is the part the 108 shape gets right.
- Permuter (passes swap_logical, do_while, noop_node, invert_if, cond_split, tail_return, goto_exit,
  dead_wrap; -n 800, -j 2, stopped after about 15 min): 0 outputs, best 108.
- Conclusion: the remaining 108 is the station-head duplication plus the 101-arm position. Source forms
  that give one station block change the cross-jump direction, and the two-copy form cannot merge the
  heads. Needs a new idea (for example a structure where the station head is one block with two
  predecessors and the Update tail stays merged), not more reorderings.

## Agent cheap8 (Char::UpdateFleeOrRunning_5504F0)
Start 50, final **49** (kept), not matched. `NO_PCH=1 quick_score.sh` line.
- Kept: `Fix16 sprite_z = field_80_sprite_ptr->field_1C_zpos;` read just before the `set_xyz_lazy_420600` call
  and passed as the third argument. The original loads the zpos field first (`mov 0x1C(%edi),%edx` before the
  sine/cos table loads); reading it inside the call's argument list loads it last. Remaining diff there is only
  the edx/ecx swap of zpos vs the sine temp.
- Bit insert, tried (all worse or equal): `u8 b0_v` + `((b0_v ^ f) & 1) ^ f` 214; `b0 = cond` 272; `(f & 0xFE) | (b0_v & 1)`
  56; `(u8)(((b0_v ^ f) & 1) ^ f)` 308; `((cond ^ f) & 1 ^ f)` with cast 50; the original `f ^= (f ^ v) & 1` 50.
- `Fix16 one_fp = kFP16One_6FD9E8` local for the two HasBlockAnyArrows `(Z - one)` args: 251 (worse).
  `Map_0x370* pMap = gMap_0x370_6F6268` local for the two HasBlockAnyArrows calls: 177 (worse).
- `sprite_z` declared at function scope with the assignment at the call: 49 (no change).
- Permuter, 402 compiles on the 49 base (swap_logical, noop_node, invert_if, cond_split, tail_return,
  reorder_saves, temp_for_expr, --auto-method-aliases): no improvement.
- Remaining diffs: the get_block arg register/push order (target keeps z in eax while y/x are computed, we push
  z first); the kOne constant in edx (target, hoisted above both HasBlockAnyArrows arms) vs ecx; the
  `mov y` load placed after the `sub` in the target; the bit insert `((v^f)&1)^f` as before.

## Agent cheap9: HandleCarDoorSounds_4182E0 (Oct 11)

- `sound_obj::HandleCarDoorSounds_4182E0`: 88 -> 54 (kept; still WIP_FUNC, not matching). Open block only:
  `field_20_rate = RandomDisplacement(samp)` stored straight into the sample, then `field_20_rate += GetPlay(samp)`
  with the local `samp_idx_for_car` for both calls. The `s32 displacement` local is gone, so the Random result is
  no longer kept in a register across the GetPlay call. Same stored value (u32 += s32 is the same bits).
- What is left (54): the original has a 0x1C frame and ours 0x18. The original spills the Random result to a
  stack slot across the GetPlay call (`mov %edx,0x28(%esp)` ... `mov 0x24(%esp),%ecx; add %eax,%ecx`) with `samp`
  in edi. Every variant that keeps the Random result live across GetPlay (a named `displacement` local with
  `+ GetPlay(samp)`, `s32 play`, function-scope `displacement`, `Random(field_14)` + `GetPlay(samp)`) drops the
  zero constant out of ebx: the whole prologue changes (278). With `GetPlay(this->field_14)` (reload) the zero
  stays in ebx but samp moves to a reload and displacement takes edi (88).
- Tried, no gain (scores): statement orders of the open block (58-70), `s32 rate` local (54), `field_20 = disp;
  field_20 = field_20 + GetPlay` (146/54), `Random(this->field_14)` with `GetPlay(samp)` (278), `disp` at
  function scope (278), the close block unchanged (it already matches apart from the frame shift).

## Agent near13 (Oct 11): AdvanceAlongRailway_4E6660 (4, unchanged), DetectCarAhead_44D1D0 (16, unchanged)

Goal was to replace the gotos with the structure the original had (threaded flags, trailing ifs). Neither
function moved; no source change kept. Scores are `NO_PCH=1 quick_score.sh`.

- `Map_0x370::AdvanceAlongRailway_4E6660` (4): the two `goto done` as `dist = 0` (the loop test is then threaded into `jmp exit`
  but the dead `xor %ebp,%ebp` stays, 55); `if (side == half) {== arm} else {!= arm}` (1342/1354, the layout
  changes). Folded spellings of the == arm's 1s with `pPrev = pBlock` after the call (`!bTurned`, `bTurned + 1`,
  `bTurned == 0`, both args): all fold to the same constant web (48). What the C2 logs say about the 48 (copy
  after the call, the original's IL position, 9.6f agrees): opdump (10765bbd) shows all 22 `1`s as one web
  (`163` reload at the top, placeholder uses everywhere). priolog logs TWO priority passes for it: the whole web
  (-282/-352, fails to colour) and then the splitter's piece, which is the set of live blocks where ebx is free:
  base (copy before the call) 9 blocks, prio -8, stops at the == block's first instruction (the copy); copy after
  the call: the piece also takes the == block up to the copy (`211:3 212:ref`, prio -15) and so the two pushes.
  Growth is set-based (it skips the != arm where to_centre holds ebx and continues into the == block), so the
  original must have an ebx conflict (or a different web) in the == block before the pushes that leaves no trace;
  not found. `ralog --force` to reg 0 on that piece ICEs (p2/main.c 494), so "no register" can't be simulated.
  A mirror dir of Source/ with the variant copied in (`try.sh`) scores variants in parallel without touching
  Source/; the C2 variants (ildump, ralog --force) build fine into a scratch dir by overriding `patch_c2.X`.
- `CarAI::DetectCarAhead_44D1D0` (16): root cause of the al/cl swap found, no source form yet. opdump/priolog:
  `next_idx` (symbol, prio 36 = 3 refs x N=6: copy-def, store, cmp) and `last_idx` (prio 52 = 4 refs x 6 + 4:
  load-def, dec-use, dec-def, cmp, + the conditional store) are coloured in priority order, so last takes eax
  first and next gets ecx; the arrow_idx reload piece (prio 24) then prefers next's ecx (the weight-1 ecx
  preference car7 saw is the copy hint to `next`). The asymmetry: `arrow_idx + 1` loads the *register* symbol
  arrow_idx into a temp, so the `inc` temp coalesces into arrow_idx's piece and `next = t` stays a copy (3 refs),
  while `arrow_count - 1` loads the address-taken (memory) arrow_count, so the `dec` temp coalesces into last
  (4 refs). Equal priority would do (next's tie 1417 > last's 1414). Confirmed both ways: `s8 count =
  arrow_count;` right after the call, used only in the tail (count's reload piece takes the dec, last 3 refs)
  gives next=al/last=cl exactly, but count's spill slot is a third byte slot (arrow_count 0x11, arrow_idx 0x12,
  count 0x13 vs the original's 0x12/0x13, 176); making arrow_idx's address escape (diagnostic) also flips the
  tail (next gets the load+inc, 5 refs) but changes the middle. A `count` copy used in the middle checks
  (178/18), `count` assigned in the tail (substituted, 18), `(u8)arrow_idx + 1`, `(s32)arrow_idx + 1`,
  `arrow_idx + (u8)1`, `last = arrow_count; last--`, the store before `last`'s def, `(void)&arrow_idx`, a
  reference alias: all 16/18. `arrow_count - 1` re-read in the store block gives arrow_count a reload web in
  the tail (cl) and next=al, but the two `- 1` are not CSE'd (two decs, 84/92/100). The tail of 9.6f 0x42C8B0
  has the same `inc %al` / `dec %cl` / `cmp %cl,%al; jbe` shape, with arrow_idx at 0x12 and arrow_count at
  0x13 there. Permuter 730 compiles on the `next > last` form: only the behaviour-changing store move (14).
  Still needed: a source form in which the tail's `arrow_count` read is a register-symbol copy without a
  third byte slot, or `arrow_idx`'s tail read a memory operand, or last with 3 refs.

## Agent cheap10 (CreateRoadblock_575FF0)
- Start 122, final 122 (NO_PCH=1), not matched. Source left unchanged (no legit improvement found).
- Tried, all worse or equal: function-scope `u8 bEdge;` with `bEdge = 0` in both arms (188, the misc7
  recipe, alone); function-scope bEdge for the y arm only (122); assigning the outer `y_bottom`/`zpos` in
  the y arm instead of shadowing them (184); `u8 width` hoisted to function scope (319); `tries` declared
  after `angle` (122); `s32 tries` (1140).
- The remaining diff is stack-slot assignment across the whole body (0x20/0x24/0x28/0x2C/0x30 and
  0x7C/0x84/0x88 swapped), plus one early `mov 0x80(%esp),%eax` before `push %edi` in the original that
  our code loads after the `jne`. Not reached by declaration order or shadowing tweaks.

## Agent cheap11: Map_0x370::AdvanceAlongRailwayChecked_4E7190 (no change kept, score 92 -> 92, not matched)

- Start 92 (NO_PCH=1 quick_score). Permuter run was refused by the auto-mode classifier (CPU/workload
  reason), so only manual variants were tried. None lowered the score; the source is unchanged.
- Skeleton (`permuter_score.py --skeleton`, control flow only): 12 on the baseline. Items 0-92 of the
  jump/call sequence already agree; the divergence starts at the green branch's `if (!pBlock || !green)`
  (target `jne 26` straight to the join, ours to the not-green block) and again at the slope re-lookup
  (target `call get_block(z); bTurned=1; jmp 26`, ours falls into `pBlock != pPrev`).
- Tried, all worse than 92: `bTurned = 1` at the end of the to_edge block (130); at its top, inside the
  `if (!pBlock || !green)` branch (92, same); the slope branch setting `bTurned` and skipping the
  `pBlock != pPrev` block via `else if` (206); the `else if` alone, keeping the original store (128);
  `z = last_z` moved to the top of the to_edge block (458).
- Read of the original (asm listing): the constant cached in `%ebp` is 1 (`mov $1,%ebp`, used by the
  second switch's `up_1` store), ours caches 4. The `bTurned` store is in the slope re-lookup path
  (`call; mov %eax,%esi; movb $1,0x11(%esp); jmp`), not in the to_edge branch. That fits a source shape
  where the slope path skips the `pBlock != pPrev` step, but the else-if form scores worse, so the
  original's order of the `SnapZToRailway_4E65A0` call relative to the slope lookup is still open.

## Agent near14 (Oct 11): IsThreatToSearchingPed_4661F0 (294 -> 4, MATCH), UpdateImmobilized_5520A0 (12, unchanged)

- `Ped::IsThreatToSearchingPed_4661F0` 294 -> 4 (**MATCH**: the asm is identical, the 4 is `permuter_score.py`'s
  penalty for the two COMDAT inline copies `Max_41E130`/`IsInvisibleOnFoot_433DA0` where the original calls the
  exports; the full build verifies it, 3392/3392). What it took, in order:
  - Mode 1 is `return gSearchingPed_6787DC->IsPedAThreat_Inline_465D00(this);` after the three common checks
    (9.6f 0x437670 calls 0x4371D0 = IsPedAThreat there). The inlinee's `return 0`/`goto ret_false` become
    `jcc 8FD` into the function's own exit and the two `player_idx` locals get separate slots (0x2C/0x30, inlined
    locals never share), which the hand-expanded copy with gotos could not give (the second IsRespect site's
    `test %al; jmp` tail merge appears by itself). `if (...) return 1; return 0;` is 362 vs `return ...;` 407.
  - The inlinee calls `IsInvisibleOnFoot_433DA0` out of line only because its front-end size is above the nested
    budget (42 here, 71 in HandlePedHitByObject_45D000, which inlines it): the header's `return a && b;` was 35
    (free). Rewritten as the matched out-of-line copy's body (`if (a && b) return 1; return 0;`, 47); the
    inline copy now calls it instead of writing the test out (45D000 stays 0).
  - Mode 3 is `!(Fix16::MaxAbsDistance_42A6B0(x, y, pS->get_cam_x(), pS->get_cam_y()) <= kFpQuarter)`: with the
    inlinee charged first, the nested budget (42) sends its `operator-`/Abs/Max out of line by itself.
  - Modes 4/5: `a = atan2(dy, dx); rel = SubAng16(a, pS->GetRotation()); range = SubAng16(gDummyPedAng, word);`
    with `Ang16 a; Ang16 rel; Ang16 range;` at function scope (9.6f default-constructs three Ang16 at the top)
    and a local `SubAng16` = `NormalizedAng(lhs.rValue - rhs.rValue)` (by-value `s16` -> the dword store before
    the out-of-line ctor). The function-scope `a` is the enregistered `mov (%eax),%si` copy before the
    GetRotation call; `rel` enregistered in `si` gives the 16-bit reload `mov 0x14(%esp),%si` right after the
    ctor. Block-scoped `Ang16`/`s16 rel = ...rValue` forms all load a dword (4-byte slot) or at the wrong place.
  - The mode 5 calls take `gSearchingPed_6787DC->get_cam_x/y/z()` as arguments (9.6f), not sx/sy/sz locals:
    head merging hoists the three loads before the `je`, with the type compare between them.
  - Frame: `Fix16 dx, dy, dx2, dy2, dz` at function scope (v2: 84 -> 4). Function-scope locals never share a
    slot, which is exactly the original's layout (0x3C..0x4C each its own slot) while the mode 1/3 temporaries
    do share (0x28..0x30); one shared `dx/dy` pair gives 124.
- `Char::UpdateImmobilized_5520A0` (12, unchanged). New data: opdump shows our reload
  `field_184_pObj2C = field_7C_pPed->field_184_pObj2C` is the second web of the kind-4 local (coloured; scores
  eax 0 / ecx -1 disallowed / edx 0 -> eax), `field_7C_pPed` a kind-3 CSE temp (ecx) and `->field_4` a kind-3 CSE
  temp coloured eax first (prio 64 > 32). The original's `edx` needs either eax disallowed for that web (a
  conflict with the field_4 temp or the first read) or an IL-temp reload with the cursor at edx and `pPed` not
  dying there. Block-local `Object* pObj` (merges into the dying `ecx`: 18), `Sprite* pSrc` (32-162),
  pMySprite before/after (148/12), direct re-reads (32), reload before the `= 12` store (130). Permuter 600
  on the block-local form: no improvement.

## Agent cheap12: Ped::CalcApproachPointNearTargetPed_4645B0 (266 -> 257, not matched)

Scores are `NO_PCH=1 quick_score.sh` (identical with PCH). Kept: `radius = kFpThreeEighths_67878C;` moved
above `angle = kAng180 + rotation;` in the first (target moving) branch (266 -> 257). No header edits.

Tried and rejected (all scores worse than 257):
- `kAng180 + rot` operand swap (`rot + kAng180`): no change (266).
- `Ang16(a.rValue + b.rValue, (u8)0)` in the first branch: 324. It gives the target's `call Normalize`
  (`Ang16(s16,u8)` ctor, Normalize_406C20 out of line), but the sum goes to a 0xC temp, not the angle slot 0x10.
- `angle.rValue = kAng180.rValue + rot.rValue; angle.Normalized_406C20();` (with radius before, after or between):
  694-708. The first branch then matches the original's `mov %cx,0x10; lea; call Normalize`, but the frame moves:
  the sine temp of case 0 lands at 0x14 instead of 0x20, so every later jump offset shifts (the score counts
  unaligned lines, and jump targets are not masked).
- Same with the constant loaded first (`angle.rValue = kAng180.rValue; angle.rValue += rot.rValue;`): ~700.
- Splitting all 18 `angle += kAngN;` into `angle.rValue += kAngN.rValue; angle.Normalized_406C20();`: 524.
- Swapping the operands of `AddAng16_ool_4645B0`'s `a.rValue + b.rValue`: no change (257).

What is left (diff ~840 lines): the first-branch `Ang16(&value, 0)` is out of line in ours (the `const s16&, s32`
ctor, AssignNormalized) where the original inlines the `(s16, u8)` normalizing ctor; the case 0-7 blocks are
then offset by the first branch's size, so the jump displacements of every case differ. The first-branch
temp slot (0x10 angle vs 0xC value) and the sine temp (0x20) need to be fixed together.

## Agent cheap13: MapRenderer::Draw_4F6A20 (0x4F6A20), 154 -> 154 (no change kept)

Not matched. Source left as committed (score 154). Skeleton and call order already match (`permuter_score.py
--skeleton` = 0, call targets fine); `--structure` = 50, so the rest is register allocation and stack layout.
Current diff is confined to the top of the zLayer loop body (the first ~130 asm lines); the four inline
AddToDrawList loops, the draw loop and the tail match except the zLayer register at the tail (ebx vs ebp).

Analysis (9.6f 0x472110 disassembled from 9.6f.exe, VC7, not inlined, for shape only):
- The first differing instruction is `xor %ebx,%ebx` vs `xor %ebp,%ebp`: zLayer's first register piece. In the
  original, zLayer is in ebx only from entry to the `shl` of `zLayer << 14` (stored to slot 0x28); afterwards it
  lives in the memory slot 0x10 and is reloaded. ebx then goes to the zoom (`mov %eax,%ebx`), ebp to the
  numerator's high word (`mov %edx,%ebp`).
- priolog (scratch copy of the toolchain, not build_vc6) on the current source: the `zLayer << 14` CSE temp
  has prio 202 and takes ebp, so the column width (`layer_column_width`, ebp in the original) is spilled to
  0x28 in ours. The original's CSE temp is spilled, which means its web is live through the gZCoordFp block
  without a reference there: in the original, `gZCoordFp_6F6518 = Fix16(zLayer)` does not reuse the top's
  shl (it reloads zLayer and shifts again), and only `depth_bottom` reads the slot. Ours CSEs gZCoordFp with
  the top value. Every spelling of gZCoordFp tried still CSEs (see below), so this is the open point.

Tried, all 154 or worse (quick_score, same main tree):
- min_x/max_x order swapped (214); `half_x + x` operand order, `Fix16 cam_x` copy, `min_fx/max_fx` temps (154).
- gZCoord_6F63E0 / gZCoordFp order swapped (154); gZCoordFp from `gZCoord_6F63E0` (300); `Fix16(zLayer*1)`,
  `zLayer-0`, `(s32)zLayer`, `Fix16(Fix16(zLayer).ToInt())`, `+ Fix16(0)` (154, all CSE the same).
- Outer loop as while with `zLayer++` / `+= 1` / `= zLayer + 1` at the bottom, `for ... += 1`, `++zLayer` (154).
- `z_dist` local for the numerator (154); `zoom` local before the numerator (212); `zoom` first (212).
- `if (zLayer > 0)` for `!= 0` (156).
- `s32 top_layer` moved after the gScreenScaleBottom store (196). In the original the gZCoordTop store uses a
  fresh `mov 0x10(%esp),%eax; inc %eax`, after the division; ours still computes `lea 1(%edx)` early.

Not done: the permuter (lock held elsewhere, per instructions). The next step is the colour model for the
top block, not spelling variants: spill the CSE temp by making its gZCoordFp use come from a separate block,
or raise `layer_column_width`'s priority, and check with priolog (ralog/priolog variants built under a scratch
root with `VC6_TOOLS`-free `patch_c2.X` set to a scratch dir, see `Scripts/regalloc/README.md`).

## Agent cheap14: Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0 (53BAC0)

- Start 463, now 217 (NO_PCH=1 quick_score), still WIP_FUNC. Changed only `Source/Particle_4C.cpp`.
- **Kept:** `max_sub_state = 14;` moved before the `set_id_lazy_4206C0` call in the `field_38_state == 31` arm. It puts
  `max_sub_state` in `bl` as the original does (463 -> 219). Behaviour is unchanged: the set_id call does not read it.
- **Kept:** the two `gParticlePosX_6FD388`/`gParticlePosY_6FD38C` updates swapped (x first, then y): 219 -> 217. Independent globals.
- **Tried, no gain:** folding `spread_val` into one `Ang16` declaration (neutral, 463 -> 463), `offset.y` before
  `offset.x` (worse, 463 -> 471; 219 -> 221 on top of the max move), operand order / `+=` / commuted multiply in the
  spread (neutral), a function-scope `Ang16 angle` without init (neutral), `xpos`/`ypos` chained-assign split (worse),
  `gun_angle` flattened out of its block (544) or made function scope (530), `car_angle` from `pGun` directly (645),
  `max_sub_state` as a ternary at the declaration (225) or after the spread (563), a second `if (state == 31)` for
  `max_sub_state` (548).
- **Structure:** the skeleton score goes 3 -> 5 with the moved max. Target keeps the set_id inline in the 31 arm with
  `mov $0xE,%bl` after its call and `je` to the join; with max first VC6 threads the inline's equal-id branch away.
  The moved version is still the best score, so the skeleton is not the goal here.
- **Still differs:** the whole frame (target slots: angle word 0x14, ypos 0x18, pCar 0x1C, pB4 0x20, xpos 0x24,
  spread word 0x28, zpos 0x2C, u8 temp 0x30; ours are permuted), `gun_angle` reloaded through `edx` (target `eax`),
  and the set_id inline layout in the 31 arm. Not matched. The permuter was not run (instructed to skip /tmp/permute.lock and do
  manual variants), so a permuter pass is the next step.

## Agent cheap15 (ParticleManager::GunMuzzelFlash_53E970)

- Start 444, end 444 (no change kept). Not matched. Main tree `Source/ParticleManager.cpp` is unchanged.
- Diagnostics (NO_PCH=1): `--structure` 183, `--skeleton` 12. The diff is mostly register/stack, but the car
  corner rotations also differ in call kind: the original calls `Multiply_408680` explicitly for every product
  and `Negate` as an inline `neg`, while the baseline's `corner_N.RotateByAngle_40F6B0` calls the `operator*`/
  `operator+` copies out of line.
- Operand order: `197 + palette` at each of the three `set_id_lazy_4206C0` sites, alone: 444 each (no change).
  `Fix16 dy` declared before `dx`: 444. `Fix16 zpos` moved above the `field_46`/`field_48` stores: 468 (worse).
- Rotation spellings (header variants, all local to the call sites):
  - `corner_1.RotateByAngle_OOL_40F6B0` (x: `x.Mul(cos).Add(y.Mul(sin))`, y: `(-x_old).Mul(sin).Add(y.Mul(cos))`):
    corner_1 matches the original's call order (skeleton 12 -> 11, structure 183 -> 182), score 444, so not kept.
  - `corner_2` in the same spelling: 574/575. `RotateByAngle_all_out_of_line` on both corners: 1078 (skeleton 27).
  - `RotateByAngle_NegOOL` on both: 1078. Hand-spelled corner_2 bodies with every add/neg inline or out-of-line
    (8 combinations, with and without the corner_1 change): 544 to 1134. All worse.
- The original's second car section (state 41) has an inline `add` between two `Multiply` results and an extra
  pair of `Multiply` calls the baseline does not make. Matching it needs the inline budget of the whole function
  (the inline/out-of-line split of the Fix16 operators is budget-sensitive, see docs/matching_quirks.md on inline budget),
  not a local statement change. Not pursued further.

## Agent cheap16 (TrafficLight::Init_5C1D00, 738, no change kept)
- Start 738, final 738 (no change kept, `Source/TrafficLights.cpp` is byte-identical to the base). Not matched.
- Structure: `permuter_score.py --skeleton` gives 0 on the function (branches, block order and call order match);
  `--structure` is 466, all of it block-internal scheduling and register/stack choice. So this is not a control flow issue.
- Top of function: the original keeps x in `ebx` (loaded at entry) and the masked y in `edi` (loaded first, shifted for
  the first ctor). Ours gives `ebx` to y and `ebp` to `this`, and the original spills `this` to 0x14. Frame 0x24 vs ours 0x28.
- Tried (all 738 unless noted): explicit `Fix16(x), Fix16(y)` in the FindGround call (870), `Fix16(y, 0)` (1343),
  `Fix16 zpos;` declared then assigned (1715), `s32 zi` / `(u8)` block_z, `s32 yi = y` for the call, `u8 xs = x` for the
  call, `u8 block_z;` declared before the call, `zpos.ToInt() - 1` without the u8 cast, operand order `y + h - 1`,
  `w + x` / `x + w - 1` / `y + h` in the pavement and road-type calls. None lowers the score.
- Not tried: the permuter (`/tmp/permute.lock` was held by another sweep, not waited on). A `this`-spill or
  parameter-priority change needs a structure that changes the register weights of x, y and `this` in the first block.

## Agent cheap17: SpawnTrainsFromStations_578860 (Oct 11)
- Start 601, end 601 (no change kept, main tree untouched). Not matched.
- `--skeleton` scores 0 (same jumps, block order and call order); `--structure` 274. So the rest is in-block
  scheduling, slot numbering and frame size (ours 0x58, original 0x68; original `this` at 0x3C, ours 0x2C).
- Argument evaluation order in the first arm (dir 4): the original computes the x sum (`__allmul` + `Fix16(x)`)
  before `GetWagonType_577f80(j)` and the y sum (`Fix16(y) + kTrainStopBlockOffset_6FEF88`, y byte kept in a stack temp 0x2C)
  after it. Ours computes the y sum before the `__allmul`, and the x sum after the call. Tried:
  - `u8 sy = stop->field_2_y` local with `Fix16(sy)` at the y arg: 601 (identical asm, VC6 CSEs it).
  - `s32 wt = GetWagonType(j)` local before the spawn: 866.
  - `Fix16 xpos = x + dword*Fix16(j+1)` local before the spawn: 724.
  - `u8 sy` plus `Fix16 xpos` plus `wt` together: 696.
  Local splitting of the args only moves the scheduling the wrong way; the original's order is not a plain
  statement order.
- Eight inlined `SpawnCarAtCorrectZ_Scaled` sites each keep their own `temp_z` (the `lea` temps, one per site),
  and the original's frame is 16 bytes bigger. A per-site temp is what the inline gives already, so the
  remaining gap is the slot numbering; not explored further (it would need a file-local copy of the inline).
- Unexplored: a file-local copy of the spawn inline with function-scope temps (the inline's header is shared
  with ImGuiDebug and Police_38, so it must not change there).

## Agent near15 (ChangeMenuPage_4B3170, Char::UpdateWalking_54DDF0)

- `Frontend::ChangeMenuPage_4B3170` (start 353, final **8**, not matched; kept). What moved it, in order:
  - `SetPlySlotIdx_4C5920(field_70 = field_6E = Create_Player_Setting("plyrslot"))` as one chained assignment
    gives the original's `mov %al,%cl; mov %ax,0xD72; push %ecx; ...; mov %ax,0xD74` (the pushed byte is a temp of the
    *call result*). With an `s16`/`DWORD`/`u16` local, `(u8)`/`(char_type)`/`& 0xFF` casts, a `u8` copy local
    (forward-substituted) or a chain on a local (c2), VC6 pushes `%eax`. That byte temp is one round-robin pick,
    which also fixed the eax/ecx/edx rotation of the three switch bodies and `setne %dl` after it (353 -> 543 on the
    line count, because the loops then diverged, but the structure was right).
  - The permuter (on that base) found: a block-local `u8 game_mode_2` for case 7 (separate from the DEAD-page
    `game_mode`; it shares 0x2C with the lea temp and the function-scope one gets its own slot) and
    `StrToUpper(player_name)` once after the quit/non-quit if/else instead of in both arms: 543 -> 214. Each alone is
    worse (527 / 232).
  - The TAG loop as a select: `s32 time = GetTime(i); if (time <= best_opponent) time = best_opponent;
    best_opponent = time;` gives `mov (%edx),%ecx; cmp %edi,%ecx; jg; mov %edi,%ecx; mov %ecx,%edi` and raises
    best_opponent's colour priority so it takes edi across the three loops (int-i ebp, the reloaded u8 i ebx) with
    the ebp reloads at the merge / on the two edges as in the original: 214 -> 16. The ternary
    `best = time > best ? time : best` and `if (GetTime(i) > best) best = GetTime(i)` both spill best (ebp + 0x14).
    Only works together with the goto-free tail (below); on the goto version it gave 208.
  - The two gotos (`goto lose` from HasQuit(user_idx), `goto draw` from the unknown-mode else) are
    `s32 user_value = 0; if (HasQuit(user)) user_value = -1; else if (FRAG) {...; user_value = X - best;} ...`
    then `if (user_value > 0) win else if (< 0) lose else draw`: VC6 threads the constants into the two jumps,
    tail-merges the three `sub %edi,%eax` and gives the `jge draw; jmp lose+7` over the edge reload block. Same code
    as the goto version (0 lines), so kept as the readable form.
  - The last FatalError pushes 0xA5 = `Gta2Error::NoValidMenuOptions`, not `FileOpenError` (0x10): a 3-byte
    `push` difference that showed up only as the final `jne 0x925/0x922` offsets. 16 -> 8.
  - Left (8): `saved_main_stage`/`saved_is_bonus` swapped (0x2A/0x2B, both 1 byte, 2 refs). The frame list
    (slotlog, `Scripts/regalloc/README.md`) orders equal-count symbols by which one reached its final count first in
    the IL walk (0x1072EE45: a new symbol is appended after the same-size ones, a count increase moves it ahead of
    strictly smaller counts), i.e. saved_is_bonus (its test load comes first) before saved_main_stage (reloaded in the
    not-bonus arm). The original needs saved_main_stage first. Tried: all 6 store orders, declaration order, block
    scope for either/both, `bool`, `if (saved_is_bonus)` arms swapped (28), compare operand order, a `u8 saved_main`
    register copy (22), a `u8*` to it (8), the DecodeStage by-ref inline (same code as the written-out shifts). A third
    ref of saved_main_stage still present at frame time (e.g. the DecodeStage store eliminated late) would explain it.
  - Also: `DecodeStage_453A60(GetStage(), &main_stage_idx, &bonus_stage_idx)` and
    `DecodeStage_453A60(bonus_count, &saved_main_stage, &bonus_count)` (the 9.6f shape) compile to the same code as
    the written-out shifts, contrary to the old comment.
- `Char::UpdateWalking_54DDF0` (184, unchanged, nothing kept). 9.6f (0x49A560) calls GetBlockTypeAtCoord (0x420420) at the
  pAhead site and tests the copied result (`mov %al,%bl; test %bl,%bl; mov %bl,0x28; jne`), so the 10.5 site is the
  inline with its return value copied to block_type. The `Map_0x370::GetBlockTypeAtCoord_420420` inline there gives
  the original's `and $3,%bl; test %bl,%bl; mov %bl,0x1C` (the compare is on the copy, not folded into the `and`)
  but the non-null arm first and the null arm (`xor %bl,%bl; mov; jmp`) after the fall-through `ret` (204); a
  helper spelled `if (!pBlock) return 0; return ...` or `return !pBlock ? 0 : ...` gives the original's null-first
  layout but folds the test (188-192); `u8 t = 0; if (pBlock) t = ...` 703. All helper forms also give
  `mov %ecx,%edx; mov gMap,%ecx` (the inline's `this` temp takes ecx and evicts z) where the original keeps z in
  ecx and loads gMap into edx (`mov %edx,%ecx` before the call); the direct get_block call loads gMap into ecx after
  `push z`. The conveyor-add order (second spot) not revisited.

## Agent near16 (ChangeMenuPage_4B3170 8, Char::UpdateFleeOrRunning_5504F0 49; neither moved, nothing kept in Source/)

- `Frontend::ChangeMenuPage_4B3170` (8, unchanged). Only the `saved_main_stage` (S) / `saved_is_bonus` (B) slot
  swap is left. New tool `Scripts/regalloc/reflog.py` (slotlog + one `@REF` per counted reference, in the frame
  walk's order) confirms the mechanics exactly: the walk (`0x10724286`) goes over the block list in layout
  order, D operands then S operands, +1 per stack-symbol operand (kind 2, or kind 6 with a stack base; register
  placeholders and references through the frame symbol don't count), on every instruction (bit 0 of `[ins+9]` is
  set at creation and never cleared). Base order: 22 S store, 23 bonus_count, 24 B store, 25-26
  bonus_stage_idx, 27 **B test load**, 28 bonus_count = 0, 29 **S load** (the splitter's region-entry load in the
  not-bonus arm), ... so B reaches its final count 2 first and is listed first. Post-frame passes delete only
  register copies here (12 `mov reg,reg`), no memory refs, and the target has no sign of a cross-jump or head
  merge around the test (nothing between `test` and `jne`, no extra jumps into 0x2D8-0x2FB). So the original
  needs S's second memory ref before B's test or a third one, and no source form gives that with the same code:
  `u8 cmp_main = saved_main_stage` before the test flips the list (S first, correct slots) but hoists the load
  above the test (8, different diff); a copy in the arm (`cmp_main = saved_main_stage` in the not-bonus arm,
  decode into cmp_main in the other) keeps the load in the arm and the wrong order (8); explicit shifts, a `u8
  code` temp, `s8` B, self-assignments (folded), `if (B) decode; if (!B) bc = 0` (20, decode arm first, like the
  swapped arms), `if (!B) bc = 0; if (B) decode` (threaded early, identical to base: 8), the compare as nested
  ifs (12), pPage before the test (134), a `pSlot` pointer to the plySlots entry (120), S/B as `u8 saved[2]`
  or a 2-byte struct (102: same code, the frame shrinks by 4 and everything moves). Permuter 1500 on the base:
  nothing. Frame packing note (not in the README yet): the 1-byte locals land in the top bytes of 4-byte
  granules (bsi at 0x1F in 0x1C, S/B at 0x2A/0x2B in 0x28, nothing references 0x1C-0x1E/0x28-0x29), and the
  first of the two in the list takes the lower byte; `user_idx`/`opponent_idx` have one more ref in the list
  than in the final code, so a post-frame pass can drop a memory ref, but not one of S here.
- `Char::UpdateFleeOrRunning_5504F0` (49, unchanged). The `+2` callee penalty is the out-of-line `Max_41E130` COMDAT
  (the inliner already leaves both `Abs` and `Max` out of line inside the inlined `MaxAbsDistance`, as the
  original's `436A50, 436A50, 44E540` calls show: budget 23 at those sites). The bit insert: the target's
  `xor %edx,%ecx; and $1,%ecx; xor %edx,%ecx` has the `&&` temp as the xor's destination (dies there) and the
  flags load second. Every spelling that puts the `&&` value first in the source (`bf.b0 = cond` 271, `(cond ^ f)
  & 1 ^ f` 271, `s32`/`(s32)` 271, `bool b0_v` 215, `cond != 0` 239) comes out with the flags load first and a
  copy (`mov %ecx,%ebp; xor %edx,%ebp`), and the and/or form (`(f & 0xFE) | cond` 63, `(u8)cond` 51); C2 orders
  the commutative operands itself (the "rank" also open in `SpawnCarOnRoadNetwork_4458B0`). Not solved.

## Agent near17 (Oct 11): HandleCarDoorSounds_4182E0 (MATCH), CloneColumnWithoutBlock_4E8370 (8, unchanged)

- `sound_obj::HandleCarDoorSounds_4182E0` 54 -> 0 (MATCH_FUNC, full build 3393/3393). The open-door block is
  the same source form as the close-door block: `field_14_samp_idx = get_samp_idx_for_car_417D70(pCar, 1, b);
  field_3C = 0; field_20_rate = RandomDisplacement_41A650(field_14_samp_idx) +
  gSampManager.GetPlayBackRate_58DBF0(field_14_samp_idx);`, no local at all. VC6 then calls Random first
  (the forwarded store value is `mov %eax,%edx; push %edx`, kept in `edi` for GetPlay), spills the Random
  result to the 0x1C frame slot across GetPlay, and the zero stays in `ebx`. In the close block the identical
  form gives GetPlay first with `push %eax` and a reload for Random, as before. The permuter's `u16
  samp_idx_for_car` (34) was a fake: `and $0xFFFF` only moved the jump offsets. Assignment chains as the Random
  argument (`Random(field_14 = samp = get(..))`, near15's pattern) 58-278, `Random(samp = get(..)) +
  GetPlay(samp)` 88, `Random(field_14 = get(..)) + GetPlay(field_14)` 4 (only the `field_3C = 0` store is
  scheduled before the get call), `s32 displacement` with the chain 278. `get_samp_idx_for_car_417D70`'s
  `s32` return and the `u32` field / `u32`/`s32` parameters are fine as they are.
- `Map_0x370::CloneColumnWithoutBlock_4E8370` (8, no source change kept). New findings, all on the hoisted form (`new_idx`/`pNew`
  before `if (do_drop)`, 292-323):
  - The exact original allocation (column_idx `eax`, offset `ecx` -> 0x18, this spilled late, `mov
    0x20(%esp),%al; test`) appears when BOTH arms end with their own `field_360 += ...; return new_idx;`
    (permuter early_return, 72; `m1`/`m2`/`u1`/`u2` in /tmp/claude-0/agents/near17): the only diff left is
    that the do_drop arm keeps its own tail copy with an epilogue instead of jumping to the else arm's. With
    one `return new_idx` after the if/else (f2, `+=` in each arm, 310) or one `+=` after it (a5, 292) the
    allocation is wrong again; replacing either `return new_idx` by `return 0` breaks it too (650/676), so the
    second return reference of `new_idx` is what flips it (new_idx's eax copy hint / the `this` reload piece
    then takes `ecx`, and column_idx colours into `eax` at prio -7 unsplit). `u16 new_idx` on f2 (permuter,
    42) has the same effect through a conversion temp but adds `and $0xFFFF`. No effect on f2 (310): `u32`/
    `const`/function-scope `new_idx`, `(s32)` casts, `pNew` from `field_360` directly, `pNew` at function
    scope (292 on a5), `u32 offset`/`height`, declaration order.
  - Why the two tails don't merge (cjlog, built into a scratch dir): FlowOpts compares the pair (`@J` lines 47
    vs 80, identical op lists `c:1 c:1 c:45 c:1 c:33 c:50 c:1 c:52 c:1 c:52`) and rejects it, with 3 or 5
    predecessors of the exit label. In the arm form (base), the three `+=` copies survive until the second
    FlowOpts call (ildump 10765cc7 -> 10765cda) and are then merged into the copy that FALLS THROUGH into the
    `return new_idx` label (the label moves to the else arm's copy); with per-arm returns the exit label's
    fall-through predecessor is the out-of-line `return -1` block, so nothing matches. The original's tail
    (one block at 0x218 with its own epilogue copy, `return -1` last) therefore came from a `+=`/`return`
    join, not from two returns. Open: a form with the join AND two eax-hinted references of `new_idx`.
  - Permuter: 1500 on a5 (new passes) -> 42 (u16) / 72 (per-arm return); 400 on m1 -> nothing better.

## Agent near18 (Oct 11): UpdateImmobilized_5520A0 (12, unchanged), SCRCMD_STORE_CAR_INFO_509180 (80 -> 46), AdvanceAlongRailwayChecked_4E7190 (92, permuter only)

Scores are `NO_PCH=1 quick_score.sh`. No header edits; only `Source/ScriptThread.cpp` changed.

- `Char::UpdateImmobilized_5520A0` (12, unchanged). ralog/priolog on the base: the reload
  `field_184_pObj2C = field_7C_pPed->field_184_pObj2C` is a coloured web (prio 32, tie 185) with scores eax 0 /
  ecx -1 (its own preference, disallowed) / edx 0, coloured after the `->field_4` temp (64/182) and the sprite
  `this` temp (32/340, the shared `this` symbol of all set_xyz_lazy expansions, hence the high tie). Whenever ecx
  is allowed it takes ecx (`set_xyz_lazy_inlined_420600` copy at this site, 18; direct re-reads / `Sprite* pSrc`
  forms, 32: there the reload is a block-local temp merged into the dying coloured pPed `mov 0x184(%ecx),%ecx`,
  while at the matched v60 site pPed is a fresh temp and no merge happens). The target's edx therefore needs the
  reload to be a coloured web whose eax is disallowed, i.e. live across the `x` temp (`mov 0x14(%eax),%eax`, prio
  36, pref eax) or the field_4 temp; no spelling found that extends it there without code changes. Also tried:
  checks through pPed with the local only after the store (12), reusing the function-scope `v60`/`v54` for
  field_4 at the init site (32), 0-4 unused dummy locals (12), permuter 1500 with the new passes and
  --auto-method-aliases (12).
- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180` 80 -> 46 (kept: else branch `gStoredCarId = pChar->field_16C_car->
  field_6C_car_id`). Priolog on the base: pParam2 prio 7 (7 refs, +18 from the tail block whose N=3 includes the
  shared `8` constant range of `CanAlloc(8)`/`Reassign(8)`), 3 prio 7, zero 2, 4 -25; colour order pParam2 (esi),
  3 (edx), zero (edi), 4 (ebx, folded because ebx would be its only user). Any form that removes pParam2's
  else-branch reload reference (prio 7 -> 1) gives the original's zero esi / 4 edi / pParam2 ebx AND the
  `mov gStoredCarId,%eax` load: `gStoredCarId = gStoredCar->field_6C` in the else (48, forwarded, no reload),
  through pChar (46, reload `mov 0x16C(%edx),%edx` instead of the original's `mov 8(%ebx),%edx`), the permuter's
  dropped store (44, rejected). The original keeps the pParam2 reload, so its pParam2 prio must come down (or
  zero up by 6) elsewhere: the tail block's N (the `9` diagnostic, 20) or the prologue/store/is_bus blocks. The
  remaining diff in every variant is the `3` constant (ecx in the original, ours edx): the gStoredCar web for
  IsDeactivated/MarkForDespawn (prio 14) is coloured before `3` (7) and takes ecx; `3` would need prio > 14 or an
  ecx preference. Tried without effect: SetUniNum/DespawnSoon/MarkForDespawn written out (80-122), `u8`/`s8`/`s16`/
  `u16` CanAlloc parameter (80, constants keyed by value), `u32` gStoredCarId (80), operand order of the id
  compare (80), permuter 1500 with --calling-conventions/--auto-method-aliases (only convention changes and
  dropped stores) and 171 with the structural passes (80).
- `Map_0x370::AdvanceAlongRailwayChecked_4E7190` (92): permuter with switch_dup/tail_return/invert_if/swap_logical/cond_split/goto_exit/
  do_while/noop_node/dead_wrap: no improvement in 1253 compiles. No manual work.

## Agent cheap18

- `sound_obj::HandleVocalStreamSwitching_57DF10`: start 108, final 108 (no source change kept). Not matched.
- Permuter (`-j 2`, passes switch_dup, tail_return, invert_if, swap_logical, cond_split, goto_exit, do_while,
  dead_wrap, `--auto-method-aliases`): about 140 iterations in 35 min (the wine compile is the bottleneck),
  0 outputs below 108. Stopped there.
- Tried: one station block selected by a single flag, `bool bStation = (eq) ? bStationChanged : bFast;`, then
  `if (bStation) STATION; else if (eq) Update; else MODE;`. Score 319, reverted. The `!changed` Update
  is then a separate return path, not the cross-jump the target has (`je` into the SetVocalPos tail).
- Conclusion: the 108 is the station-head duplication, as logged by cheap7 and sound2. Not a permuter-reachable
  shape.

## Agent near19 (EmitFlameStreamSegment_53F4C0 MATCH, GunMuzzelFlash_53E970 444->391, UpdateWalking_54DDF0 184 unchanged)

- `ParticleManager::EmitFlameStreamSegment_53F4C0` 66 -> **0** (kept, `MATCH_FUNC`). The last 66 were EH states and the
  frame: the original enters with state 4 and sets no state in the car branch, ours had state 3 plus `movb $4/$5/$3`
  around the `Add_40AC50`/`GetPointVelocity` temporaries. What fixed it, in order (NO_PCH=1 quick_score):
  - `Fix16_Point point_velocity;` at function scope (the 5th tracked point, entry state 4) and the plain inline
    `operator+` in `pos += offset + pSprt->get_x_y_443580()`: the inline is charged (81, udt-abort) and called out
    of line with no EH state for the temporaries. 168 (budget off: PolarToCartesian's first `operator*` and the
    first car rotation's lost their inline).
  - `Ang16 angle` at function scope as 9.6f (0x48D4E0 constructs it first): its free ctor site moves before
    PolarToCartesian, so `sites_left` there drops by one and the nested budget is back to 57. 128.
  - The first car rotation then needed +25..+231 front-end size (`inlsim.py --scan`). Code-neutral size found by
    measuring single spellings with `inl.sh` (size= line): `Fix16_Point vel(0, 0)` +8 and `vel = Fix16_Point(0, 0)`
    +22 (an implicit int -> Fix16 conversion is 14 nodes each; explicit `Fix16(0)` args are 14 smaller, so
    `New_53E3C0(.., Fix16(0), Fix16(0), Fix16(0))` costs -42), `Fix16 zpos; zpos = ...` +9, `x = x | n` +6/+11,
    `!= 0` +2/+3, `Fix16(expr)` casts +2 each, `Ang16(expr)` +7. With vel's two forms: 3 (only the ped branch's
    `Add_40AC50` symbol and its temp slot differed).
  - The ped branch must call the same `operator+` symbol (the original calls 0x40AC50 in both branches): the plain
    operator there adds a charged site after the rotations, which needs +27 more size: `zpos` declared then
    assigned, `field_4_flags = field_4_flags | 1`, `field_2C_flags = field_2C_flags | 4`,
    `CheckSpriteMovementRegion_5A2500() != 0`. 0. The slot story: block-scoped `point_velocity` gives the original's
    ped temp slot (shared, F+0x44) but a `movb $4` state store; function-scoped gives entry state 4 and the temp in
    the car temps' slot (3). With the plain operator in the ped branch the temp lands on F+0x44 anyway.
  - Probes (`/tmp/claude-0/agents/near19/probe/p1.cpp`): a tracked block-scoped object always gets a state store
    at the first call while it is alive, also when declared after the calls (`P pv; pv = g();` stores before `g`);
    copy-init from any call expression, even through a `(POD&)` cast, is RVO'd (no copy, no temp slot). An unused
    `Fix16_Point` gets an EH state but no frame slot; a `Fix16_Point_POD` local is enregistered (no slot, stores
    dropped), a `Fix16_Point` is address-taken by the EH registration (2 refs = its stores).
- `ParticleManager::GunMuzzelFlash_53E970` 444 -> **391** (kept): `a2->field_30_sprite_type_enum == car_2` (the original
  compares memory, the getter loads first) and `corner_1.x = ...; corner_1.y = ...;` as two statements (the original
  evaluates x before y; `SetXY_432860`'s by-ref arguments go right to left). The same for corner_2 is worse (512).
  Frame/EH analysis of the original: 5 tracked points at the top (vel at F+0x34, offset F+0x2C, three without a
  slot = unused), 3 in the car block (corner_1 F+0x1C, corner_2 F+0x24, one unused; the ped `operator+` temp shares
  corner_2's slot), the unused `sine*r`/`cosine*r` products call 0x408680 = the same symbol as the rotations' out-of-line
  `operator*`, so they are `operator*` sites (PolarToCartesian with unused dx/dy) or everything is `Multiply_408680`.
  Rotation budgets from the call pattern (method-call argument before `this`: `y*sin` is visited before `x*cos`):
  corner_1 nested budget in [42,52), corner_2 in [52,57), ped rotation in [57,99), ped PolarToCartesian in [57,114).
  The current source already has those nested budgets by luck; declaring the 3+1 unused points (`Fix16_Point x;`,
  42 charged each plus a dtor site) needs +180..+209 caller size with explicit `Multiply_408680` (g2/g4 in the
  scratch dir), +252 with PolarToCartesian sites; `get_x_y_443580()` instead of `get_x_y()` saves 2 sites and 116
  budget (+90..+131 left). Unused points written `Fix16_Point pos(0, 0)` are free sites and land exactly in the
  window, but their zero stores stay (frame 0x54). Not solved: where the original's extra ~100 nodes of
  code-neutral source are.
- `Char::UpdateWalking_54DDF0` (184): read only, no new idea beyond the logged ones (the two spots are the
  `GetBlockTypeAtCoord_420420` inline's arm order plus unfolded test, and the conveyor add order).

## Agent near20 (SetupMenuStringsOptionsElements_4B0220 130 -> 84, UpdateWalking_54DDF0 184 unchanged)
Scores are `NO_PCH=1 quick_score.sh` lines. Only `Source/Frontend.cpp` changed (two spots in 4B0220), no header edits.
- `Frontend::SetupMenuStringsOptionsElements_4B0220` 130 -> 84, not matched. (1) The page 6 `GetCenteredXPos_4B0190`
  call for `options[0]` reads `0x4860(%esi)` in the original = `field_136_menu_pages_array[6].field_4_options_array[0]
  .field_6A_font_type` (the option's own, never written, font field), not `field_120_selected_font` (130 -> 128; the
  cheap3 entry's "reads from another address" was this). (2) The page 10 `elements[0]` font store and the following
  `GetCenteredXPos` argument are two separate loads of `field_130` in the original (`mov 0x130,%dx ... mov 0x130,%ax`)
  where ours CSE'd one: the decompiler's `v46` was real, `s16 v46 = field_130;` used at both sites gives the two loads
  (128 -> 84; the block-local is forward-substituted into each use). The cheap3 `v38` finding for page 6 is the same
  mechanism. Look for more such pairs if someone continues: every `GetCenteredXPos(..., field_1XX, ...)` next to a
  `.field_6A_font_type = field_1XX` store.
- What is left (all scheduling of register-only instructions among a totally ordered store chain; `sched.sh` shows
  every store depends on every later store, so the store order is the IL order and only constant defs, `lea`s and
  `add $0xC,%esp` move): the top block (`mov $3,%ebp` / `movw $0x10,0x134` placement: all 360 orders of the first six
  statements swept, none below 84), `xor %edi,%edi` / `mov $0xC5,%eax` / `mov $0x96,%ebp` constant defs that the
  original issues right after the preceding call or block top while ours places them two IL instructions before the
  first use (priority = first use + 4 in the sv.py log, so ours cannot hoist them; the original's defs sit at the
  start of the web, cause unknown: not /G5-/G6, not a statement order), eight `add $0xC,%esp` placements, the
  `0x17C/0x136` constant register swap on page 1 (the permuter's move of `elements[7].shape = 4` earlier fixes it
  but breaks the `0x1520` store order, 118 from 128), and the `lea`/`push` rotation around the page 14 wcsncpy calls.
  `regsearch.py` (scratch copy, X pointed outside build_vc6): stock 42 lines, best 40 with window 14 at 76, so the
  window limits are not it. Permuter (store/decl passes, 3500 compiles over two runs): 118 from 128, 84 from 84.
- `Char::UpdateWalking_54DDF0` (184, unchanged). New facts on the pAhead spot from priolog: with the
  `GetBlockTypeAtCoord_420420` inline the `this` temp is a coloured range (kind a0804, prio 24 = 4 * N_join) and z's
  ternary web has prio 20 (defs in the two `sar` arms, N = 2 each, plus the use in the join), so `this` is coloured
  first and takes ecx by the call affinity, z moves to edx (`mov %ecx,%edx; mov gMap,%ecx`); the original keeps z in
  ecx and loads gMap into edx before `push z`, i.e. z was coloured first or the this load is a round-robin temp with
  eax (y) and ecx (z) busy. A named `s32 z` (ternary, if/else, `z = ToInt(); if (frac == 0) z--`), with the inline,
  a local null-first/non-null-first helper, or the direct `get_block` call: 184-714, none changes the order. The
  unfolded `test %bl,%bl` needs the and-arm to fall into a join that tests a copy; all inline forms give it only
  with the non-null arm first.
- Late finding on 4B0220, not kept (84 -> 244): the page 5 `elements[1].font = gFrontendHeadingFont_703C3C` statement is the decompiler's
  `v34`: `s16 v34 = gFrontendHeadingFont_703C3C;` right after `elements[1].ypos = 185` and `... = v34` after the two 197 ypos stores gives
  the original's IL (the global load before the ypos stores, the `v2` reload, then the font store: the block-local is
  NOT forward-substituted past the this-> stores, which may alias the global). What breaks is the colour order: v34 is a
  coloured range (prio 204 = 4 x 51 ranges in the block) and takes eax before the 0xC5 constant (ecx), v2's reload
  goes to edx; the original has 0xC5 in eax, v34 in dx, v2 in ax, so eax must have had a positive score for v34 there.
  `u16`/`s32`/function-scope/other-position v34 all 244, `const s16&` 84 (same code as no local). Worth combining with
  whatever lowers v34's eax score; the shape is right.

## Agent near21 (Char::HandleGenericCollision_54A530 267 -> 16, IsMoveOntoSlopeTileBlocked_4E0130 not touched)
`NO_PCH=1 quick_score.sh` lines. Only `Source/char.cpp` changed (the function body), no header edits. Scratch with every
variant and its diff: `/tmp/claude-0/agents/near21/v/` (v1..v11), inline-budget logs in `inl/`.
- 267 -> 208: the whole jump-over layout (the `cmp $3,8(%esi); jmp` block and the `bNoJump` re-test after the
  Jumping_15 `ret`, B's non-player `else if` block in the middle of the side cascade, A/J right after DoJump) comes
  from two things together: (1) two `DoJump` sites in `if (!player) { if (!pChar) DoJump(); } else if (state_1 == 3)
  DoJump();` order (the player copy is the one deleted by the "jmp into the code that falls into the label" cross-jump,
  so it must be the arm written second... it is the `else` arm, which the DFS visits first) and (2) the second test
  written `if (bNoJump) { B } else { Jumping_15 handling }` (bNoJump positive). With that, RPO lays out
  `T P Q D X E B [arms] A J JOIN`, dupB rule 1 moves `A J` up behind D's `jmp A`, and the N block lands between the
  side-0 arms by itself. Either change alone is worse (char8's 573 for the swap, 496/510 for two DoJump sites).
- 208 -> 152: pChar arm as `pSprt = pChar->field_80_sprite_ptr; corner_ang = kAng45; pSprt->field_0 = kAng0;` (pChar
  load picks eax first). Block-local `Fix16 dx = sin * vel; Fix16 dy; dy = cos.Multiply(vel);` in the player arm
  (char2's frame fix, now a real gain).
- 152 -> 16: the cascade's three normalised compares are the 9.6f operators: `hit_ang < kAng180_6FD936 + corner_ang`
  and `hit_ang < kAng180_6FD936 - corner_ang` (`-corner_ang` too, 17/16 either way). Only the operator form makes
  corner_ang a dword range in edi with 32-bit `add %edi,%ecx`/`sub`; every explicit spelling (`Ang16(k.rValue +
  corner_ang.rValue)`, `s16`/`s32` corner_ang locals, by-ref helpers with `Normalize_406C20`, `s16 value` + cast) keeps
  the 16-bit `add %bp,%cx` and a separate dword temp for the `neg` (probes in `probe/q*.cpp`).
- What is left (16): the operator sites call the out-of-line COMDAT copy of the inline `Ang16::Normalize()` while the
  other six sites (`Ang16(...).Normalized_406C20()`) call `Normalize_406C20` by name: two call targets where the
  original has one, so the real verifier would also fail. The way out is the full 9.6f shape, checked as far as:
  `-pSprt->field_0` with the real `RotateAndTranslatePoint_42A720` inline (its nested budget 75 gives exactly the
  original's first-subtraction-inline / Multiply-Negate-Add out of line pattern, v11), player-arm
  `Fix16 dx; Fix16 dy; Ang16::PolarToCartesian_41FC20(field_40_rotation, field_38_velocity, dx, dy);` (fixes the last
  register difference in that arm: `mov (%edi),%dx`, `lea`, cos in eax), arm2 `field_0 + kAng180`, side-0 `field_0 -/+
  kAng90`. That shape (v11, 327) has every block and call right except that the three side-1 `Normalize` must inline
  (nested 56-61 < 67) while side-0's stay out of line (53): `inlsim --scan` says the caller's front-end size must be
  +140..+195 (2857-2912 vs our 2717), i.e. the original source carried that much more statement/expression text, or
  ~160-390 less charged budget before the side cascade. Using the hand-expanded `_OOL` helpers instead mixes
  `Multiply_408680`/COMDAT `operator*` names (v10a, 339: same mixing problem). `PolarToCartesian` for the
  `target_x/target_y` block is wrong (2131). Not tried: `__forceinline` on one of the three RotateAndTranslate sites
  (frees 231 budget, inside the window), padding statements.
- Dead ends: `s16 corner_ang` (241), by-ref helpers (176), inline `Normalize()` through a file-local helper at the
  `.Normalized_406C20()` sites (1927: nested budget 72 > 67 inlines the loop there).
- `Map_0x370::IsMoveOntoSlopeTileBlocked_4E0130` (442): not worked on (time).

## Agent near22 (Char::HandleGenericCollision_54A530 16 -> 0, MATCH)
`NO_PCH=1 quick_score.sh` and plain `quick_score.sh` both 0. Only `Source/char.cpp` changed (the function body, the
now unused `RotateAndTranslatePoint_OOL_42A720` helper removed), no header edits. Scratch: `/tmp/claude-0/agents/near22/`
(`v/` variants with diffs, `inl/` budget logs, `sim.py` = inlsim driver that reports the OOL Normalize sites per
top-level site after `--rm`/`--free`/`--scan` edits, `try.sh`/`inl.sh` mirror scorers).
- Start from near21's v11 (every Ang16 normalise as the plain operator, real `RotateAndTranslatePoint_42A720`,
  `PolarToCartesian_41FC20` in the player arm). The original has 18 normalise sites: 9 out of line (the COMDAT
  `?Normalize@Ang16` is fine for the verifier as long as nothing calls `Normalize_406C20` by name), 9 inline, cut
  between side 0 and side 1 of the cascade. With `Ang16(const s16&, s32)` (44) inside `operator+` (54), a site inlines
  its Normalize iff budget_after_charge / sites_left >= 111, so the window is B(side0) < 111*L and B(side1) >= 111*(L-2)
  with B(side1) = B(side0) - 98: about 124 budget = 62 front-end nodes wide.
- Target block (`target_x/target_y` from field_40): 9.6f calls PolarToCartesian_41FC20 there too, and
  `PolarToCartesian_41FC20(field_40_rotation, kFpFour_6FDA04, target_x, target_y)` gives the original's inline sine
  multiply + out-of-line cosine multiply through the nested budget, with ONE multiply symbol (the named
  `Multiply_408680` in v11 was a second call target). near21's 2131 for it was the frame: `Ang16 rot` (never
  referenced, copy-propagated) owned a slot; `Fix16 step_x; Fix16 step_y;` at function scope (used by BOTH
  PolarToCartesian calls, the player arm's included, like `x_vec/y_vec` in ContinueMovementAfterCollision_54B8F0)
  gives the same frame. Separate block-scoped dx/dy in the player arm plus 3 PolarToCartesian expansions flip the
  player arm's multiply to `imull (%ebx)` (orig `mov (%ebx),%eax; imul %ecx`); so do the 9.6f `GetWidth_420590()/
  GetHeight_447E10()` getters and explicit `Fix16(member)` copies: all left as field accesses.
- `GetDepth_492170() > kFP16Half` in the else branch must stay a getter: the field access swaps the compare's registers
  and the tail's `mov %dx,0x2A(%esi)`.
- With that shape (v13) every remaining diff was the budget: `v13 + 65 x (void)0;` scored 0. The window needed
  +123..+184 front-end nodes; measured code-neutral spellings (inl.sh size= line): `!= 0`/`== 0` on 18 pointer/bool
  tests +40, declared-then-assigned xpos/ypos +18 and target_y +9, `default: break;` ~+8, explicit
  `Fix16(gCharB4_Saved_*)` copies in the five saved-position restores +45, `(x == y) != 0` on the two Ang16
  compares +2 each; `this->`, parentheses, `(u8)` casts, `!(a == b)`, declared-then-assigned u8/bool are +0.
  Final size 2779 = the bottom of the window (2779..2840).
- Not needed: `__forceinline`, `s16 corner_ang`, by-ref helpers (near21's dead ends).

## Agent near24 (Oct 11): SCRCMD_STORE_CAR_INFO_509180 (46 kept / 80 in the true shape, unchanged)

Scores are `NO_PCH=1 quick_score.sh`. No source or header changes kept (mirror-only experiments in
`/tmp/claude-0/agents/near24/`, opdump/ildump C2 variants built there, `v.py` splices `variants/*.cpp`).

- `ScriptThread::SCRCMD_STORE_CAR_INFO_509180`: the committed 46 keeps the else-branch read through pChar; the
  shape the original's asm forces (else reload `mov 8(%ebx),%edx`, the 9.6f 0x4790F0 structure) scores 80, and
  everything below is about that 80. Two independent colour-order facts remain, both pure priority (priolog):
  (A) zero (2) must be coloured before pParam2 (7) (gives zero esi, pParam2 ebx because of the pPointer edi
  conflict, 4 edi); (B) the constant 3 (7) must be coloured before branch 1's IsDeactivated/MarkForDespawn
  gStoredCar web (14, tie 45), else the web takes ecx and 3 gets edx. Term breakdown: zero = 5+4+4 (c=1 stores in
  the three SetUniNum blocks, N=5/4/4) - 11 (live through B4..B7 and the CanAlloc test block; it is not live
  after a SetUniNum block); pParam2 = 14 (B1 def, N=7) + 8 (store, N=4) + 18 (tail: 3 loads, N=3 with the
  forwarded gStoredCar web and the `8` symbol) + 6 (is_bus block) + 6 (else) - 45; 3 = 5+4+4+2 - 8 (live
  through the `cmp 5`/`cmp 2` blocks of branches 1 and 2 up to its `cmp 3`); web = 10+4+4-4. (A) needs -6 on
  pParam2 or +6 on zero, (B) +8 on 3 or -8 on the web; no spelling found that changes any of these.
- Constant-symbol rules read off opdump at boundary 10765bbd (op 0x163 const defs): a literal gets a symbol
  only when one use can share a def with another; a later use reachable from an earlier use hoists the def to
  their nearest common dominator (2 and 4: `cmp 2`/store 4 in MarkForDespawn + the SetF98 tail -> def in the
  `id == gStoredCarId` block; 8: CanAlloc(8) + the tail's Reassign(8) -> same block, which is why the tail
  block has N=3); uses in sibling arms get one def each (3: one `mov $3` per SetUniNum site, first in walk
  order), and a literal with one use per sibling arm (5, 7, the else's 8 in the CanAlloc(9) diagnostic) gets no
  symbol at all. The def site is the statement of the first use (zero in B1 after the calls, `1` at
  `if (CanAllocateOfType(1))`), not a call-free block (replacing CanAllocateOfType by a field test does not
  hoist 3). Constants are keyed by value only: `3u`, an enum-typed 3, and a `uni_num - uni_num` SetUniNum body
  (3 refs of the inline parameter, still substituted) all leave the d9 diagnostic at 20.
- Inline `this` handling (opdump 10765baa): SetUniNum, MarkForDespawn, DespawnSoon and SetF98To2IfNot4 get a
  kind-4 local for `this` (2+ uses, one load each), IsDeactivated's single use is the global placeholder itself;
  CSE then merges MarkForDespawn's local load with that use into one global web (the `mov gStoredCar,%edx`).
  So N in the SetUniNum blocks is {1, SetUniNum this, 3, zero, web} = 5 (branch 1) / 4 / 4 and nothing in the
  asm can add a range there; the only -6 for pParam2 would be the tail block without the `8` symbol (near18's
  CanAlloc(9) diagnostic: 20, with (B) left).
- Tried at 80, no change: merged `pChar && pChar->field_16C_car` condition, no pChar local (CSE'd
  `pPointer->field_8_char`), `has_car_403B80()`/`get_car_416B60()`, IsDeactivated written as
  `field_88 != 7`; arm swap `if (!gStoredCar) {...} else {...}` 376; first argument via `pCmd->field_8`: 86
  (pParam2 5, prologue loses the `mov gBasePtr,%eax` copy). Permuter on the 80 shape with
  --auto-method-aliases, 630 compiles: best 50 = the else's `gStoredCar = ...` store dropped (rejected); on the
  46 shape with the structural passes it exhausted after 167 compiles at 46.

## Agent near23 (Char::UpdateFleeOrRunning_5504F0 49 -> 30, UpdateImmobilized_5520A0 12 unchanged, UpdateWalking_54DDF0 184 read only)
`NO_PCH=1 quick_score.sh` lines. Only `Source/char.cpp` changed (state_1 body plus a `static inline s32
IsOnSlopeBlock(gmp_block_info*)` helper right before it), no header edits. Every other MATCH_FUNC of char.cpp
re-scored identical to the base. Scratch: `/tmp/claude-0/agents/near23/` (`v/` variants with `.out` diffs,
`ra/d1p` priolog, `f96_*.txt` 9.6f dumps, `perm/` permuter run).
- `UpdateFleeOrRunning_5504F0` 49 -> **30** (kept, `v/d1.cpp`). Two changes together:
  - The bit insert `((v ^ f) & 1) ^ f` with the `&&` value FIRST (no `mov %ecx,%ebp` copy) comes from the
    value being an inlined helper's return: `field_58_flags_bf.b0 = IsOnSlopeBlock(pBlock)` with the helper
    written `if (a && b) return 1; return 0;` (s32 return). Every direct spelling (`bf.b0 = cond`, named
    `s32`/`u32` locals, if/else-assigned local, `u32 flags` copy of the field, helper `return a && b` or
    `return r` with a local) keeps the copy form (271/299/253 only for the if/return helper). All other
    xor/and/xor inserts in the exe (CopyStatsFromPed, state_0) are the copy form, so state_1's site is special.
    9.6f has no call there (/Ob0), so the original was probably a macro or a `__forceinline`-free equivalent;
    the helper is just the IL shape.
  - near9's get_block shape: `pBlock = get_block(X.ToInt(), Y.ToInt(), Z.ToInt() [- 1])` in each arm of
    the b0/frac/z if-else, no `zpos` local (VC6 tail-merges the two calls). Alone it shifts the insert by a
    byte (195); with the helper the whole get_block + insert section matches.
  - Left (30): (1) HasBlockAnyArrows arms: `kFP16One` in edx (target) vs ecx; everything else there (gMap
    `this` loaded before the sub, Y after) follows from that one register. (2) the set_xyz site: `sprite_z`
    edx / sine ecx swapped and the sine spill store before the cosine load (one round-robin pick off; it was
    already so on the 49 base). Tried for (2): `Sprite* pSpr` block local (129), `Fix16 vel` local (56),
    commuted `sine * vel + x` (30). Permuter 1500 on the 30 base (swap_logical, noop_node, invert_if,
    cond_split, tail_return, reorder_saves, temp_for_expr, named_op, switch_dup, --auto-method-aliases): 30.
- `UpdateImmobilized_5520A0` (12, unchanged). New data points: the 9.6f version (0x496880) also re-reads
  `0x184(%ecx)` after the `= 12` store and loads field_4 once, so the source is the reload (direct re-reads
  or a reassigned local give the same IL). Unrelated webs elsewhere don't move the site-1 register
  (a `Sprite* pSpr` local in the sinking case: identical 12), so the colour tie is not a global counter.
  Keeping the local live across the store (no reload) hoists the sprite load (130); one direct re-read
  argument among local ones 144-158; direct re-reads for the checks 162; `SetStateInitPending_433B50`
  inline at both sites 264.

## Agent near25 (ChangeMenuPage_4B3170 8, SetupMenuStringsOptionsElements_4B0220 84; neither moved, nothing kept in Source/)

- `Frontend::ChangeMenuPage_4B3170` (8, unchanged). Re-checked the frame walk with reflog (scratch
  `/tmp/claude-0/agents/near25/rl.sh` prints score + the walk positions of the four byte locals): base order is
  23 S store, 24 bc, 25 B store, 26-27 bsi, 28 B test load, 29 `bc = 0`, 30 S region-entry load, 31-33 bc
  (decode arm), 34 bsi (compare). New things tried, all identical walk (8): `u8 saved_main_stage = 0` at the
  declaration, `saved_main_stage = 0` after the compare block, `saved_main_stage = saved_main_stage` in the
  not-bonus arm (dead stores and self-copies are removed before the frame pass, no extra ref), the B test through
  a pointer / `(&saved_is_bonus)[0]` / `== 0` (all normalised to the same `mov 0x2B,%al; test`). The opdump at
  the frame boundary (10765c2d, build with `build_opdump.py`) confirms S's only memory operands are the top store
  and the splitter's entry load in the `bc = 0` block. Noted for whoever continues: the post-frame passes do change
  memory reference counts in this function (the final asm has 17 refs of `stage_idx` 0x14 vs 16 in the walk, and
  8 of `user_idx` 0x24 vs 9: copy elimination can turn a `mov reg,reg` into a slot reload and a reload into a
  register use), so the original's S may have had a frame-time ref that the final code no longer shows; a
  mechanism for S (a value that is only ever in memory before the test) was not found.
- `Frontend::SetupMenuStringsOptionsElements_4B0220` (84, unchanged). Only one new probe: the top block's store
  chain in the original is `0x134, 0x136, v2 spill 0x10(%esp), 0x13A, 0x13C`, which looks like
  `field_134 = 16; number_of_options = 3; v2 = ...;` but that order moves the `gText->field_10` load below the
  two stores (loads don't cross stores), so v2's `mov %ecx,0x10(%esp)` is a spill store placed by the spiller,
  not an IL store: v2 must stay first (near20's sweep stands). Priolog on the base: only 4 constants are
  coloured webs (1 ebx, 0 edi, 3 ebp, one more ebp), the 0xC5/0x118/0x17C/0x136 constants are block temps.
  sched.sh on the base (`/tmp/claude-0/agents/near25/sched_4B0220.txt`) shows how the constant defs are placed:
  CSE puts a constant's def in IL right before its first use (`mov ebx,1` is s15, its store s16), the scheduler
  gives it priority = that store's + 4, and consecutive chained stores differ by 2, so the def of the constant
  used by the k-th store of a block has the priority of store k-2 and lands two stores earlier. The original's
  defs at the block top therefore mean their first-use stores are EARLY in the IL store chain: in the top
  block the original's chain is `0x134, 0x136 (bp), v2 slot store, 0x13A (bl), 0x13C (di), 0x13E`, ours
  `0x134, 0x13A, 0x13C, 0x136, v2, 0x13E`; `number_of_options = 3` right after `field_134 = 16` with the v2
  store third needs v2 computed first (its load can't cross the stores: tested, worse) but stored after
  `0x136`, i.e. v2 held in a register piece and spilled late, or the load kept in a temp used twice. Same
  reading for the other hunks (`xor %edi,%edi` after the call = the first `%di` store is early in that chain,
  `mov $0xC5,%eax` at the top = `ypos = 197` is the 2nd store of its block in the original IL). Not resolved.

## Agent near26 (Oct 11): IsMoveOntoSlopeTileBlocked_4E0130 442 -> 290 (kept), not matched

- `Map_0x370::IsMoveOntoSlopeTileBlocked_4E0130` 442 -> 290 (NO_PCH quick_score; `Source/map_0x370.cpp` only, no header
  edits). The y/z register swap was a priority effect: priolog gave z 80 / y 78 (z first -> edi). The original's
  up/down cases do `dec %edi` / `inc %edi` in place and then push the stepped y in the below-block lookups, i.e. the
  source steps `y--` / `y++` once before the shared `pNext = GetEffectiveBlock(x, y, z)` and reuses `y` in the
  `z > 0` lookup. With that y is referenced in the four below-block call blocks (98 vs z 76, x 68) and gets edi, z ebp,
  x ebx as in the original. The same for x in the right/left cases (`x++`/`x--`) lifts x above z (484), so those keep
  the `x + 1` / `x - 1` expressions; the pSlope branches keep `y - 1` expressions too (they return, so in-place or not
  gives the same code). The 9.6f build (0x4656D0, 23 GetEffectiveBlock calls, no other callee) has the same
  register split, so the helpers are macros or plain expressions there.
- Remaining 290 is one 2-byte difference in the first block that shifts every later jump offset: the original uses
  the GetEffectiveBlock result from eax after `mov %eax,0x24(%esp); je` (`xor %ecx,%ecx; mov 0xB(%eax),%cl;
  mov %ecx,%eax; shr`), ours reloads `mov 0x24(%esp),%ecx; xor %eax,%eax; mov 0xB(%ecx),%al`. opdump (10765bbd)
  shows pBlock as a colour candidate placeholder with the IL copy before the shift; priolog gives the whole range
  prio 14 but it never gets an @R line or a split (the split passes only cover pSlope/pBaseSlope and three more).
  A probe (`/tmp/claude-0/agents/near26/probe_gen.py`, a Probe function with the same shape) reproduces it: with
  4 cases and NO else arm after `if (p)` the first piece of p is coloured eax (`xor %ecx,%ecx; mov 0xB(%eax),%cl`),
  with 2 cases plus the else arm too, but 4 cases plus ANY else arm (a second lookup, a plain `if (z > 1)` use of p,
  a block-local q) gives the reload. Extra live-through blocks inside a case (1-6) do not switch the split off, so it
  is not a block-count threshold; the else arm of the def block's test is what matters. Colour loop: a popped range
  without flag `[lr+5] & 4` goes through 0x1074E2BC (0x1074E234 collects coloured interfering ranges, 0x1074E44A
  splits), else 0x10722650 + select 0x107233B6; a failed select is silent in ralog.
- Tried for the first block, all 290 (or 442 before the y-- change): by-value `GetSlopeStructV(u8)`, the raw
  `&gGmpSlopes[type >> 2]`, a u8 local (block or function scope), a `GetBlockSlope(pBlock)` inline, `if ((pBlock =
  ...) != 0)`, a `pTop` block-local copied into pBlock (copy-propagated into one variable), `pBlock = pTop =`,
  pNext/pBelow/pBlockBelow at function scope for the else lookup, pBlock reassigned in the else arm (294), the
  declaration order, `if (!pBlock) {...} else` (352: then/else layout flips), `if (pBlock) A; if (!pBlock && z > 0)
  B;` and `if (pBlock == 0)` re-tests (290, same CFG). Permuter 1501 compiles on the 290 base (swap_logical,
  noop_node, invert_if, cond_split, tail_return, temp_for_expr, reorder_saves, switch_dup, dead_wrap): the 258 it
  found is the inverted top `if` (a fake: the diff just aligns differently).
- Next idea: find what the original's source did in the top block so that pBlock's first piece is split off with the
  else arm present (or an equivalent shape where the else arm is not a successor of the `je`), e.g. probe variants
  of the Probe function (p_4A*.cpp) rather than the real function; each compile is ~15 s via asm2.sh.

## Agent near27 (Oct 11): Particle_4C::UpdateCollisionBurst_state_31_34_53BAC0 (123, not matched; source unchanged)

Scores are `NO_PCH=1 quick_score.sh` (raw) plus a "masked" count (same diff with jump offsets and stable_name
numbers masked, `/tmp/claude-0/agents/near27/msc.py`). The raw score is misleading here: the base (123, masked 84)
happens to have the original's byte size, so every change that moves the function size costs ~50 jump-offset lines.
The best variant (`/tmp/claude-0/agents/near27/best_masked70_Particle_4C.cpp`, raw 200, masked 70) is NOT in the tree.
Police_38.cpp (CreateRoadblock_575FF0) was not attempted.

- Real changes found (each verified against the target asm, not just the score):
  - `Fix16_Point attach;` declared before the `GetSpriteForModel_5A6A50(114)` call: the original stores EH state 2
    once before the call (`movb $2,0x74(%esp)`), ours stored 1 before and 2 after. Function 5 bytes shorter (raw 210).
  - Gun arm: `offset.x = 0; offset.y = kFP16Eighth_6FD2D0;` (x first, as in the else arm): the original's constant
    def sits two stores before the 0x64 store (near25's rule), i.e. x then y in both arms.
  - 9.6f shape (0x490130) for the three Ang16 sites, all in operator form: `Ang16 spread =
    Ang16::Fix16_To_Ang16_40F540(kFpOne64th_6FD328 * (Fix16(sub) + Fix16(rng) - kFpFour_6FD4AC))` puts the Fix16(u8) byte
    temp in the original's slot 0x30 (ours 0x10); `car_angle = pGun->field_0->field_0 + kAng180_6FD3EE;` fixes the
    `mov (%eax),%eax; mov (%eax),%ax` chain; `PolarToXY_6FD2E8(angle + spread, dx, dy)` (either operand order).
    `Ang16 spread; ... spread = ...` gives identical code. Masked 84 -> 70.
- The blocker, now understood but not solved: the original multiplies as `mov %eax,%ecx; mov kFpOne64th_6FD328,%eax;
  imul %ecx`, ours `imull kFpOne64th_6FD328` in every spelling (operand order, named locals, `*=`, explicit `Fix16()`
  copies, by-value/by-ref helper inlines, cast placement, globals defined vs extern, `+` for `-`: ~25 variants).
  opdump: the mul's D list is `[kFpOne64th_6FD328 (kind 2), temp]` for both source orders; the selection gives eax to an
  uncoloured temp and keeps the global as the memory operand. The original's form appears only when the temp is a
  COLOURED web (sound_obj::GetCollisionVolume_413A10's `ratio`): a diagnostic `Fix16 v = ...; if (timer == 100) v = k;` (a
  cross-block use) reproduces `mov %eax,%ecx; mov g,%eax; imul %ecx` exactly. A register copy of the global
  (`Fix16(kFpOne64th_6FD328)`, a helper with `Fix16 base = kFpOne64th_6FD328;`, by-value `Fix16 a` param) gives the reverse
  (`mov g,%ecx; imul %ecx`, temp in eax). So the original's `(Fix16(sub) + Fix16(rng) - k)` value was a colour
  candidate: a variable whose use reaches another block, or an optimizer (CSE) temp. No branch is visible between
  the `sub` and the `imul`, so the open question is which natural source makes it one (a folded branch, or a
  second use of the value).
- The remaining masked diffs after that: the car arms' constant registers (eax vs edx, probably the round-robin
  shift from the missing `mov %eax,%ecx` pick), the PolarToXY else arm's cos register, the tail `gParticlePosX_6FD388 +=`
  (original: both sums into edx/ecx, stru_x in edi, stores last; every scalar spelling incl. 9.6f's `+= dx + vel.x`
  gives our `add %ecx,%ebp` form; Fix16_Point forms call operator+ out of line, worse), and `max_sub_state = 14`
  after the set_id call (as the original: `mov $0xE,%bl` after the call) which spills max_sub_state (cheap14).
- Permuter (two runs, ~2800 compiles, default passes): only size tricks (`Fix16 dx_arr[2]`, duplicated statements)
  that realign jump offsets; nothing real.

## Agent near28 (Oct 11): IsMoveOntoSlopeTileBlocked_4E0130 still 290, not matched

- No source change kept (`Source/map_0x370.cpp` untouched). All work was on near26's probe (copies in
  `/tmp/claude-0/agents/near28/`: `probe_gen.py` with a case-template/tail argument, `run.sh`, `sc.sh`, `pl.sh`)
  and on scored copies of the real function.
- The 2-byte diff is settled as the splitter's choice of the first piece of pBlock: `{def}` only (store from eax,
  then-use reloads) instead of `{def, then}`. Findings from the probe (4 cases + else arm, all else equal):
  the piece grows into the then-block when the then-arm has NO definition of a stack variable there (member
  store `field_36F = get_slope_idx(p->field_B)`: direct `mov 0xB(%eax),%cl`), and does not grow as soon as the
  then-arm defines one (`b = get_slope_struct(..)`, `s32 k = get_slope_idx(..)` with no multiply, or an
  address-taken `b`). An extra live-through local defined in the def block (`k = dir * 3` before the call) gives
  the copy form `mov %eax,%ecx; mov 0xB(%ecx),%dl` (piece `{def, then}` in ecx because eax is taken in the def
  block), so the growth is per register and block-granular: it starts with the def's register and stops at the
  first block where that register is held. The same holds on the real function: with the then-arm as a member
  store it uses eax directly (352, everything else shifts), with any `pBaseSlope = ...` form it reloads.
- Not it (all 290 on the real function): `u32`/`s32 idx` locals for the shifted index (block scope), the raw
  `gGmpSlopes + (type >> 2)`, `(u8*)gGmpSlopes + idx * 12`, pSlope/pBaseSlope as a 2-element array, pBaseSlope
  address-taken, 3 vs 4 cases, fewer/more pBlock refs in the cases (probe: fewer refs or 3 cases flip p to the
  whole-range-in-eax form with reloads after calls, which is a different shape from the original's).
- priolog (`pl.sh`, `ra_base/`): pBlock whole range prio 14 (def block +32 at N=8, then-block +6, 142 of
  live-through penalties), the then-block x12 kind-3 temp (`mov %ecx,%eax; shr; lea (%eax,%eax,2)`, 5 refs,
  N=3) prio 30 coloured eax before pBlock is split; pBaseSlope -299. But the probe's p has prio 44 > its temp's
  30 and still doesn't grow, so the temp's colour order is not the (only) blocker; what in the then-block
  stops the growth when a local is defined there is still open (candidates: Chow-style colourability count of
  live ranges in the block, or the def's own interference). Next: build a probe where the then-arm defines a
  local but the piece still grows, by varying what else is live in the then-block (K5 vs L2 differ only in
  whether the local is defined there or live-through), then port.

## Agent near32 (Oct 11): Char::UpdateFleeOrRunning_5504F0 30 -> 0 (MATCH)
`try.sh` (NO_PCH compile + `permuter_score.py`, masked with near27's `msc.py`); diff and variants in
`/tmp/claude-0/agents/near32/` (`final.cpp`, `final.diff`, `v2/`). Only `Source/char.cpp` (state_1 body plus a
`static inline MaxAbsDistance_5504F0` helper right before it). Every other function of the TU compiles to the same
code as before (objdump compare, only EH `$T` names differ). Three independent fixes:
- HasBlockAnyArrows arms (the `kFP16One` edx/ecx swap): the z argument as the raw
  `(gCharB4_Saved_Zpos_6FD7FC.mValue - kFP16One_6FD9E8.mValue) >> 14` in both arms instead of
  `(Z - kOne).ToInt()`. The inlined `Fix16::operator-` (local + `Fix16(value, 0)`) leaves a different IL shape
  whose hoisted kOne load gets ecx; `Fix16(Z - kOne).ToInt()` changes nothing. 30 -> 12.
- set_xyz site (zpos/sine register swap): compute the x (and y) argument before the zpos read:
  `Fix16 nx = spr->x + sine * vel; Fix16 ny = ...; set_xyz_lazy_420600(nx, ny, spr->field_1C_zpos);`
  (also matches with a `Fix16 s = sine(...)` local before `sprite_z`, but NOT with `sprite_z` first and `s` after).
  The IL order sine-then-zpos gives the original's round-robin picks (sine ecx, zpos edx); a zpos read in the
  argument list or in a local before the call puts it first. 12 -> 2.
- The remaining +2 was the callee check: `Fix16::MaxAbsDistance_42A6B0` emits `Max_41E130`, the original calls
  `Max_44E540`. Same fix as Weapon/Police_38: a local `MaxAbsDistance_5504F0` copy calling `Fix16::Max_44E540`. 2 -> 0.
- The earlier permuter run (2100 compiles on the 30 base, default passes + `--keep-ties`) found nothing: neither
  the raw subtraction nor the argument-order change is in its pass set.

## Agent near30 (Oct 11): Map_0x370::CloneColumnWithoutBlock_4E8370 8 -> 0 (MATCH, byte-identical to 10.5.exe)

- **The fix:** the fully hoisted form (`new_idx = field_360_column_words; pNew = ...[new_idx];` before
  `if (do_drop)`, `field_360_column_words += ...` at the end of each arm) with the join written as
  `if (do_drop) { return new_idx; } return new_idx;`. VC6 folds the two returns into one block, but the colour
  pass still sees two `mov new_idx -> eax` copies, i.e. near17's "second eax-hinted reference of new_idx", and
  the join stays one tail that the drop arm jumps into (the "jmp L into the code that falls into L" rule). Found
  as the second of two `return` spellings tried on the hoisted+join form (`do_drop ? new_idx : new_idx` is
  folded earlier and gives 310). Masked 0, raw 0, `flowopt/jumps.py` same targets, all 0x2AE bytes equal to the exe.
- Why per-arm returns could never work: cjlog on near17's `m1` (per-arm `+=; return new_idx;`, the original's
  allocation, 72): the two tails (`@J` drop line 47 vs else line 80, identical op lists) are compared and rejected
  by the cost check (`Scripts/flowopt/README.md` 3a). The jumper's matched instructions summed first to last stop
  at exactly 20 (`xor` 2, `mov (%edx),%al` 2, `xor` 2, `mov 1(%edx),%bl` 3, `sub` 2, `inc` 1,
  `mov 0x360(%ecx),%edx` 6, `add` 2) plus `[jmp+0x12]` 0, and a merge needs > 20.
- Hoisted+join with one return (`f2`, 310): a global eax/ecx mirror of the target. priolog: in m1 the drop arm's
  second-loop dest pointer (prio 47) sees eax +2 from new_idx's two return copies and takes ebx; with one return
  it takes eax and new_idx is left with only ecx (the 1000-1003 ecx penalties on later ranges).
- Not needed in the end: an enumeration of all `+=`/`return` placements (597 per form), `result` locals,
  `column_idx` reused as new_idx, `new_height` variants, and the permuter on the base (1652 compiles, nothing below 8).
- Tooling note: copying a variant onto a symlink mirror (`cp v.cpp $M/map_0x370.cpp`) overwrites the linked file.
  `rm` the link first.

## Agent near29 (Char::UpdateWalking_54DDF0 184 -> 0, MATCH)
`NO_PCH=1 quick_score.sh` lines. Only `Source/char.cpp` changed (the function body), no header edits.
- `Char::UpdateWalking_54DDF0` MATCH. The last spot (the `pAhead` block type: `mov gMap,%edx` at the top of the join with z
  kept in ecx, the null arm first, the unfolded `test %bl,%bl` after `and $3`) is ONE `GetBlockTypeAtCoord_420420`
  call per z case: `if (Saved_Z.GetFracValue() == kFP16Zero) block_type = gMap->GetBlockTypeAtCoord_420420(x, y,
  Saved_Z.ToInt() - 1); else block_type = gMap->GetBlockTypeAtCoord_420420(x, y, Saved_Z.ToInt());`. VC6 tail-merges
  the two inline copies late (after colouring and the test-folding peephole), leaving only the `dec` in the arm; the
  ternary form (one call, z as a ternary argument) can't give it. Before finding it (all no gain): priolog of the
  ternary+inline form (join N=6: inline `this` def+use prio 24 beats z's 20, so `this` takes ecx), inline bodies
  null/non-null first, ternary/`r` local/s32 returns, z param types (long/u32/const ref), named `pMap`/`rMap`,
  `(*gMap).`, cast, `GetMapPtr()` inline, the 9.6f static `GetFracValue_42A630`, x/y locals before z, a z inline
  helper, eight ternary spellings of the block type. Every one-call inline form also flipped the x conveyor add order.
- Lesson: when the original has a single call whose argument alone differs between two arms (only `dec` in one arm)
  and the register/layout of the shared tail can't be reached with a ternary argument, try the call duplicated per
  branch (the permuter's `ternary_arg` pass does this): VC6's cross-jumping merges the copies after allocation.

## Agent near33 (Oct 11): SCRCMD_STORE_CAR_INFO_509180 (46 committed / 80 true shape, unchanged)

`NO_PCH=1 quick_score.sh` lines plus jump-masked counts. No source changes kept. Scratch: `/tmp/claude-0/agents/near33/`
(`mk.sh` splices a function variant into the 80 shape `b80.cpp` and prints the priolog colour list, `notes.md`).
- Priolog detail not in the earlier entries: hoisted constant defs count in the N of the block they are placed in
  (the `id == gStoredCarId` block has N=4: the field web plus the 8, 4 and 2 defs), and constant refs are c=1 only
  as a store or a memory compare operand (`mov $3`, `mov %si`, `cmp %edi,0x98(..)`), c=0 in a register compare.
- One IL knob found, no code change: the despawn chain read once (`s32 st = gStoredCar->field_88; if (st != 7 &&
  st != 5 && st != 2 && st != 3) gStoredCar->field_88 = 4;`, or `IsDeactivated()` followed by direct `field_88 != 5
  && ...` compares) moves the 0x88 load into the SetUniNum block: zero 2 -> 4, the 3 constant 7 -> 11, the
  IsDeactivated/MarkForDespawn gStoredCar web 14 -> 11. Still 80 (and 46 on the committed shape): the web wins the
  tie (47 vs 0), and pParam2 (7) still beats zero. All "read once" spellings give the same IL; only the
  `MarkForDespawn_421470` inline call gives the old one. Not applied: 9.6f calls IsDeactivated/MarkForDespawn.
  So both problems shrink to: 3 needs +1 (or the web -1), zero needs +4 over pParam2.
- A `switch` on 5/2/3 inside `if (!IsDeactivated())` gives the 3 constant 13 and ecx (the original's ecx/edx in
  all three despawn copies) but emits range compares (`cmp $2; jl; cmp %ecx; jle`), so it is no use.
- No IL change: casts/`8u`/`(u8)` on `CanAlloc(8)`, `s32 kind = 8` locals at either use, an inline function
  returning 8 (const-prop runs before the constant symbols are built), `!= false`/`!= 0` on the bool calls,
  redundant null tests (removed before priority), nested/negated forms of the gStoredCar compares, `gStoredCarId ==`
  operand swap, `is_bus(..) == false`/a bool local, SetF98 written out, a local `p` for SetUniNum/DespawnSoon, a `st`
  local in DespawnSoon (folded into the memory compare), MarkForDespawn's body with a local (header copy test).
- Worse: a local car pointer used as the else's `this` (140, pCar takes ecx from the thiscall preference), branch 1
  and 2 sharing one SetUniNum/despawn tail after their own PushCarInfo (121, different layout), different despawn
  forms in branches 1 and 2 (115, breaks the cross-jump at the PushCarInfo call).

## Agent near31 (ChangeMenuPage_4B3170 8, unchanged; nothing kept in Source/)

- `Frontend::ChangeMenuPage_4B3170` (8, unchanged). Still only the `saved_main_stage` (S) / `saved_is_bonus` (B)
  byte slot swap. New this round:
  - 9.6f (0x4587B0) has the same read / IsBonusStage / B-test / compare structure (DecodeStage is a real call
    there, S and bc address-taken; AREA_COMPLETE is not part of that block in 9.6f). No missing inline or local.
  - ildump of the base: the IL at the frame pass (boundary 10765c1a) is plain source order; after it only the
    head-merged `mov ecx,this` of the IsBonusStage arms and one decode-arm register copy change. A push-adjusted
    scan finds no other reference to 0x2A/0x2B in the target, so nothing else shares S's slot.
  - Every B-test spelling tried keeps the list order (bc, bsi, B, S): ternaries for S and bc (20), `if (B) S = ..`
    plus a ternary (20), `u8 code = bc; bc = 0; if (B) decode(code, ..)` (20), `switch (B)` (20), arms swapped (20),
    static inline helpers taking B by value and S/bc by pointer/reference (8, identical), compare-only helpers (8/14).
    A helper doing B test + decode + compare with S BY VALUE (174) is the only one that puts S before B: the param
    copy of S is loaded at the call site before the test (the hoisted-load shape, not the target). 2-byte struct
    for S/B: the struct lands at 0x1C (102).
  - Mechanism found for an invisible frame-walk reference: writing the stage_idx ternary as an if/else with
    `game_mode = GetPlySlotIdx(); saved_main_stage = ...field_1;` copied into BOTH arms (x1, scratch
    /tmp/claude-0/agents/near31/x1.cpp) gives code identical to the target except stack slots (54): the second
    FlowOpts, which runs after the frame pass, cross-jumps the two arm tails back into one, so the walk counted S's
    store twice (S reaches 2 at walk 26, before B's test at 28). But S then has 3 refs at the not-bonus load (33)
    while bsi has 2 there (its 3rd is the compare at 34), so S also passes bsi (list bc, S, bsi, B), and game_mode's
    store/reload doubles (4 refs, it leaves gm2's 0x2C slot and joins user_idx's). Dead stores added to the copied
    arms are removed before the frame pass; copying the compare into both B arms (to give bsi 4 refs) does not
    merge back because the not-bonus copy is simplified with bc == 0 known (218/262). So the target's order
    (bc, bsi, S, B) needs S to get its extra walk reference AFTER bsi's compare, or bsi to get one before the
    not-bonus load. Neither was found.
  - Permuter (default pass set, --auto-method-aliases) on the base: 1731 compiles, nothing below 8 (stopped). Note: `reorder_decls` and the `perm_*` names are not passes of this build (`cpp_permuter
    --list-passes`); a run with them dies at once.

## Agent near35 (Oct 12): CarAI::DetectCarAhead_44D1D0 16 -> 0 (MATCH)
`NO_PCH=1 quick_score.sh` lines. Only `Source/CarAI.cpp` changed (the tail_2 block and the marker), no header edits;
the other 30 MATCH_FUNCs of the TU compile to identical code (base vs new obj compare).
- **The fix:** `u8 last_idx = --arrow_count;` instead of `arrow_count - 1`, with the compare written `next_idx > last_idx`
  (the old `last_idx < next_idx` gives the mirrored `cmp`, 4). The decrement then belongs to arrow_count's own
  (memory) temp and last_idx is only a copy: priolog last 52 -> 28 while next stays 36, so next is coloured first and
  takes eax. arrow_count is dead afterwards, so no store back is emitted.
- How it was found: a small probe TU (`/tmp/claude-0/agents/near35/probe/`, `run.sh` = priolog compile + Tail asm +
  colour list) with a spilled byte `idx`, an address-taken `cnt` and the same tail reproduces the swap; ten tail
  spellings in one batch, two gave `idx` in al (`--cnt`, and the compare on the stored field, which is 96 in the real
  function).
- Diagnostics on the way (not kept): making the tail read a memory-resident copy of arrow_idx (address escape, or
  `s8 arrow_info[2]` with `&arrow_info[0]` passed) fixes the tail (next gets the load + inc, 5 refs, 60) but ends
  arrow_idx's web before the second switch, which flips the ebx/ebp halves of two `sine * kFpPoint7_6779D4` pairs there
  (the byte web's only-ebx penalty is gone): the original keeps arrow_idx live into the tail. A diagnostic later use
  of arrow_idx (`gDiag = arrow_idx` at the end) gives the right tail too (the inc temp then can't merge into the
  dying reload piece). Permuter (800 compiles, default passes + --auto-method-aliases): only the known 12.
- Lesson: when `a - 1` of an address-taken/memory local loses a colour race because its dec temp coalesces into the
  new local (4 refs), try the in-place `--a` / `a--` form at the use: the dec stays with the memory variable and the
  local drops to a copy.

## Agent near36 (Oct 12): CarManager::SpawnCarOnRoadNetwork_4458B0 MATCH (2 -> 0)
- The last diff was the `lea` operand order of `ground_z + kFP16One`. Fix: write the corner switch and the step
  switch in the 9.6f shape, `x = x + kFP16One_6777D0;` / `y = y - kFpTwo_6777D4;` instead of `+=`/`-=` (9.6f
  0x428540 calls `Fix16::sum/subtract` with `this` = the variable and stores the result back). The generated code of
  those statements doesn't change; what changes is the symbol numbering.
- Why: the commutative operand order is not a "kind rank". C2 sorts each commutative D list (0x1070A16E with the
  comparator 0x1070A298) by a key built in 0x107086A7/0x10708766 from the symbol's per-function number
  `[sym+0x1C]`: key = number << 5 (compiler temps kind 3: number << 6), bit 16 set for non-constants, larger key
  first. User locals and front-end temporaries are numbered 1..0x1F in order of first reference in the FE IL, the
  globals 0x20.. in order of first reference, and locals that don't fit into 1..0x1F overflow to 0xA0+ (inline
  expansion locals get 0x1A0+). So a local normally loses to every global (`one + ground_z` order), except when
  more than 0x1F locals/temps are referenced before it. Each `x = x + one` makes an operator+ return temporary that
  survives the FE (kind 4, low number); 6+ of them before `ground_z` push it past 0x1F to 0xA0+, above the global
  (0x23), which gives the original's `lea (%eax,%ecx)`. Single-use named locals (`s16 dir = f(); switch (dir)`,
  `s32 x_block = x.ToInt()`, `bool b = call()`) are forwarded by the FE before numbering and don't count; six
  never-used `s32 dummy = 0;` locals also matched (proof of the rule, not kept).
- Tools: `opdump1c.py` in /tmp/claude-0/agents/near36 (opdump printing `[sym+0x1C]` instead of `[sym+0x30]`) and
  `ids.sh` (number map per function). All other 247 MATCH_FUNCs in Car.cpp produce identical code.


## Agent near37 (Oct 12): Map_0x370::AdvanceAlongRailwayChecked_4E7190 92 -> 34 raw / 35 -> 18 masked (not matched, nothing in Source/)

NO_PCH private-copy scores (`try.sh`: near27's `msc.py` masked + `permuter_score.py` raw). Variant and function-only
diff in `/tmp/claude-0/agents/near37/` (`v/final.cpp`, `final.diff`, `notes.md`). Source/map_0x370.cpp left alone
(near34 owns the file this round).
- `bTurned = 1` goes at the END of the turn block (after `if (pBlock != pPrev) {...}`), as in 9.6f (0x468a37) and
  AdvanceAlongRailway_4E6660: the target's `movb $1` is the join target of both `jne`/`je`. On its own that swaps ebx/ebp (142/130).
  priolog with source names (`names.py`: `@T line=` + the function's first line; `blk.py`: per-block N and refs):
  the loop's `to_edge` (only in its block, N=10 x bw 2 x 6 = 120) must colour before the two `last_y.ToInt()` CSE
  temps (k=3, 132 = 108 first lookup - 20 through the KeepDir blocks + 44 second lookup); after them it takes ebx at a
  0/0 score tie (register order), before them ebp.
- The fix the permuter found in 2 minutes (near11 had seen it): `*pZ = *GetRailwayZBelowCoord_4E6400(&last_z, ...)`
  instead of a `found_z` local. last_z address-taken is no colour candidate, the lookup blocks lose a range and the
  CSE temps drop to 116 < 120. With the second side switch in up/left/down/right order (its bodies cross-jump into the
  first switch's) and the KeepDir inline replaced by the equivalent direct code `s32 d = Get(); if (d != 3) { d = 0; }
  new_direction = d;` (identical code, and 9.6f has no call there, so KeepDir can't have been an inline): 34/18.
  The permuter's invert_if of the loop `if` came with it but is neutral.
- Left (18 masked): (1) the out-param: the original's is in the dead `dist` parameter slot (`lea 0x5C` with 3 pushes),
  ours in last_z's slot, so the original had a separate local there and last_z off the candidate list some other way.
  Not it: `(void)&last_z`, an unused `Fix16* = &last_z`, stores through a pointer/reference local, `Fix16 last[3]`
  (VC6 scalarises constant-index arrays, still ranges), raw-mValue z args (r1: fixes the order through the z inline
  temp but loads the lookup args in another order). No other `lea` of last_z exists in the target. (2) `d` takes eax
  (prefs eax -2/-3 from the call result vs ebp -1 from the copy to new_direction) where the original coalesces it
  into new_direction's ebp. All give identical code: KeepDir nested in another inline, `const s32&`, swapped params,
  assignment inside the argument, out-reference, u32, `d` at case or else scope, `new_direction = Get(); d =
  new_direction` (copy-propagated away), the test as `== 0` or merged into `if (!pBlock || !(nd = ...))`. Zeroing
  new_direction itself (any spelling, also `^=`, `-=`, `&= 0`, `*= 0`) or a KeepDir on the test lets VC6 drop the
  zero and thread the test (136); ternaries give setne code; two-return inlines or copies in both arms add a frame slot.
- Permuter: 778 compiles on the b2 shape (found the 34), 786 on the 34 shape (nothing).

## Agent near34 (Oct 12): Map_0x370::AdvanceAlongRailway_4E6660 4 raw / 2 masked, unchanged (nothing in Source/)

`NO_PCH=1` private compiles of a copy of the TU (`/tmp/claude-0/agents/near34/`, `notes.md`, variants in `v/`).
Base for all diagnostics: `pPrev = pBlock` after `SnapZToRailway_4E65A0(x, y, &z, 1, 1)` (the original's IL position, 48 raw /
4 masked: only the two `push %ebx` differ).
- New: what stops the constant-1 piece. It grows from the top along CFG edges (je-block -> to_edge block -> then-block)
  and stops at the first block on that path where ebx is held: a diagnostic value live in ebx across the then-block's
  first call, or across the to_edge block's calls, gives `push $1` with the copy in the original's place (only the two
  diagnostic lines differ). A def of the byte candidate `bTurned` (`bTurned = 0;` or `= 1;`) at the start of the
  to_edge block does the same with one extra `movb` (46 raw / 1 masked). Not stopping it: stores to `tmp`
  (address-taken), a spilled `pPrev = pBlock` there, a `pBlock` read, `gBlockInfo0 = 0/1`, the `bTurned` store inside
  the then-block, a piece priority of -16 (no priority floor). So the original had an ebx occupant or a bTurned-like
  candidate def on that path that leaves no instruction; neither was found.
- No effect (48), to_edge block / then-block spellings: `Fix16 t; t = ...`, `Fix16(...)` copy, ctor form, `Fix16*` local,
  raw `mValue` compare, `!(to_edge <= 0)`, empty then-arm with else, pNext via `GetRoadBlockAtOrNull_4E7190`, swapped
  else tail, `operator+` angle (49), `pPrev = NULL/pBlock` dead defs before the if (removed early). Worse: an Ang16 local for
  the angle (54), a `step` local for `kFpOne - to_edge`, a char/bool/s32 flag from the compare (setg), `dist = 0`
  / `dist -= dist` / `dist = kFpZero` at the two `goto done` (11/55: dead xor/load stays).
- 9.6f 0x467110: the == block has `mov %edi,%ebx` right after the 0x467020 call too, and evaluates `kFpOne - to_edge`
  (0x401B40) before the angle argument; no extra statement visible.
- Permuter on the copy-after form (700 compiles, default passes + `--auto-method-aliases`): only re-found the
  copy-before 4.

## CarDoorAlignmentSolver_545AF0 (Oct 12): 875 -> 0 (MATCH)

- 9.6f counterpart is 0x493940 (`add_96f_target.py 545af0=493940`). `find_96f_counterparts.py` misses it (2/9
  callees); the paired 10.5 callers (0x463AA0, 0x463FB0, 0x546360) call it 21 times in 9.6f. 9.6f computes `offset`
  as `gCharB4_WorldCollisionOffset_6FD8D8 / 1` (`divide_401BF0`); adding it here changes nothing (folded).
- What gave the layout (each step checked with a C2 patched to dump the CFG before the RPO pass and a Python RPO
  replay of it; codegen order is the RPO of the first dump, taken before the flag tests are threaded):
  - sw1 (x == 0) after the if/else under `if (bFront)`: the else arm reaches the test first, so sw1 lands after
    sw2; dupB then moves sw1's dispatch and case 0 behind `y -= offset` (875 -> 809).
  - The angles after the arms: `if (!bFront) +90 else +180`, written with `Ang16::operator+`/`-` as in 9.6f. The
    nested inline budget then sends the first sites to `Normalize_406C20` and inlines the later ones, as in the
    original (332 -> 60). The old `Ang16(...).Normalized_406C20()` spellings only imitated that.
  - Doors 1/3: the -90 angle after the if/else under `if (bUnk)` puts it before the tail block, so dupB moves
    angle + tail behind case 0 (695 -> 332). sw5's `case 4: case 8:` goes after case 7 (jump table order).
- sw3 cases 9..12 written as four identical bodies: each is generated (3 round-robin picks each, so no rotation) and
  cross-jumped into one later. The extra size gives the original's inline cut-offs (sw5 case 1 inlines `Normalize`)
  and pCar keeps ebx (60 -> 14). `inlsim.py --scan` had asked for about +25 caller size; padding with `{}` gave the
  cut-offs but lost ebx.
- The last rotation (14 -> 0): sw4 cases 1/2 had eax/edx swapped, i.e. the round-robin cursor was one pick behind at
  sw4. sw3 as `else if (!bUnk)` after the `if (bFront)` switch, instead of the `else` of `if (bUnk)` with a `break`,
  moves it from after the two angle blocks to before them in codegen order. Its first pick lands on ecx from either
  cursor (eax holds y), and the two angle blocks (4 picks each, ending on edx) now run just before sw4. dupB still
  moves both angle blocks to the same place, so the layout doesn't change. The old structure needed a
  `bFront = false;` after sw2 to keep case 0 as sw2's cross-jump target; in the new one sw2 ends an arm that falls
  through, and that store now gives the case 7 merge instead (76), so it went.
- Dead ends on the rotation, for the record: an extra `Ang16` temp in sw3 case 99 fixes sw4 but rotates case 99 (8);
  casts and `Fix16` copies at the doors 1/3 head, sum operand order, `switch (animPhase)` without the cast, about 17k
  permuter compiles and a greedy search over the 19 `outAng = ...->field_0` sites didn't help. They all looked for an
  extra pick in sw4's own blocks, while the cause was block order.
- Behaviour checked against 10.5.exe: original and ours run in unicorn on the same random memory (globals, door table,
  sprite, sin/cos tables; `get_car_door_data_5AA3D0` stubbed), 100k cases, every original instruction covered, outputs equal.
  Mutants (one sign, one constant, `bFront = true` dropped) are all caught.

## ManageTrafficCarDirection_448CE0 (Oct 13): matched

- VC7 13.00 `/O2 /Ob0 /G5 /GX` compiles the source to 9.6f 0x430CC0 with only 4 jump targets different, which pinned
  the shape (every inline call is visible there) before the VC6 work.
- `kAng180/90/270` are `static` in CarAI.cpp: VC6 then propagates `target_angle = kAngX` into the first use of
  each case head (`mov kAng180,%ax; mov %ax,%bx; sub a08,%ax`). `bOnGradientSlope_677C90` was renamed (from
  `bIsOnGradientSlope`) so that `.bss` puts an even number of bytes before kAng180 (see the widening quirk).
- `field_24_flags` is written through `field_24_bf` bit by bit, as in the other CarAI functions. This gives the
  `mov $0x10,%ecx` / `or %ecx,%eax` of the first switch with no extra local, and +383 front-end units: with the
  explicit tests (`!= 0`, `!= NULL`) and braced case bodies the function is 3935 units, inside the 3933..3941
  window where `PolarToCartesian_41FC20` gets its first `operator*` inline and the east `Normalize` boundary falls
  between the `off <= c8` and `off > c8` branches. Earlier, a `(void)0;` padding stood in for that size.
- Stop blocks `b10 = false; b4 = true; maneuver = 0;`: with `maneuver = 0` first, the east tail is 20 bytes by the
  cross-jump size estimate and doesn't merge into west's.
- `Ang16& heading = field_10_angle;` before `PolarToCartesian_41FC20(heading, ...)`: see the operand order quirk.
- The scattered `return;`/`break;` after single leaf calls are not noise: deleting any of them raises the VC6 or the
  VC7 score (one-by-one check with both compilers). With the current source VC7 differs from 9.6f only in 2 `je`
  targets (which `TurnAntiClockwise` + `ret` copy survives); no single exit change or pair of flips fixes them
  without breaking VC6.

## Map_0x370::AdvanceAlongRailwayChecked_4E7190 (Oct 13): matched

- 9.6f 0x467F80 (disassembled from 9.6f.exe, `target_96f.json` has no entry) has the same structure as our source.
  Its turn block takes `pPrev = pBlock` first, which settles the old open question about that store.
- `.ToInt()` and `dist += kFpOne_6F6110 - to_edge` in place of the raw `mValue` forms: the budget workaround is no
  longer needed (all `operator-` sites inline, score unchanged at 122).
- The angle as in 9.6f, `GetAngleFace_4F78F0(ReturnAngleFromRoadDirection_4F7940(&direction) + kAng180_6F603E)`, three
  sites (122 -> 38). The nested budget sends `Normalize` out of line at each of them, giving the same code as the old
  `Ang16(... .rValue + ...).Normalized_406C20()`, but the operator's locals raise the loop `to_edge`'s priority
  (120 -> 144, above the 132 of the two `last_y`/`last_x` `ToInt` CSE temps): it takes ebp and `dist` gets ebx, as in
  the original. Moving `bTurned = 1` to the top of the turn block did the same through N (94), but the original's
  store is at the end (10.5 and 9.6f).
- Both side switches in up, down, left, right order (the only common order among the 5 of 576 that give the
  original's `mov $1,%ebp; mov $3,%ebx`): 38 -> 32.
- The last 32 lines were the neighbour arrow check. The original is
  `if (pBlock) { new_direction = Get(pBlock, 0); if (new_direction != right_3) new_direction = 0; }` followed by
  `if (!pBlock || !new_direction)` for the second neighbour, with no temp. Found with VC7 as the oracle: compiling
  candidate forms of that block in the real TU, only this one gives 9.6f's `cmp $3,%ebp; jne; test %ebp,%ebp; jne`,
  and VC6 then gives the original exactly. The forms tried before it: a `d` temp copied into `new_direction` (32, `d`
  takes eax, see `Scripts/regalloc/README.md`, "Preferences"), `new_direction` alone with `if (!new_direction)` (44,
  VC6 threads both paths), ternaries (36 or worse), a file-local inline (budget, and 9.6f has no call there).
- The single `pPrev = pBlock` before `if (dist >= kFpOne_6F6110)` that 9.6f shows still costs 42 in VC6: the
  two-arm stores stay (frame slot order, see near11 above).
- `AdvanceAlongRailway_4E6660` with the same angle form stays at 4: its last difference becomes the `pPrev = pBlock` copy's place
  around `SnapZToRailway_4E65A0(x, y, &z, 1, 1)`, and moving it after the call brings back the `push %ebx` pair (48).

## CarAI::UpdateStateMachine_44E560 (Oct 13): inline budget pinned down, not matched

The only function in the project whose inline **total** reaches the 35000 cap (simulated totals of every
function: next is ImGuiDebugDraw at 24061). Everything after the cap point goes out of line, free sites
included: that is where the original's `ForceNeutralInput_453F50`, `set_xyz_lazy_451950`, `sub_4516F0`
(`Ang16::operator+`), `PolarToCartesian_451730`, `Add_408660` and `IsLess/IsGreater` calls come from.
`0x453F50/70/90` and `0x451670..0x451950` are the COMDAT copies this TU emits, so the source calls the
inlines (`NeutralGear_42AC00`, `Accelerate_421210`, `ForceNeutralInput_42ABC0`, `set_xyz_lazy_420600`,
`PolarToCartesian_41FC20`), not the named copies.

What the original requires (from the 10.5 asm, `S` = first multiply inline, `m` = both out of line,
`O` = the whole call out of line): the 30 `PolarToCartesian_41FC20` sites are
`sssssssss mmmmmmmmmmmmm ssssss m O`, and the cap is crossed between the `gCurrCarAI_DesiredSpeed_677A8C + kFpPoint02_677B5C`
`operator+` (inline) and the following `ForceNeutralInput_42ABC0` (out of line) in the second switch's
`move_left_3` case. The 29th site (`m`) is decided by the ratio, not the cap: the `set_xyz_lazy` after it
is still inline.

Constraints found with `inlsim.py` (all 3115 matched functions re-simulated per size change):
`Fix16` `operator+/-/*` and `set_xyz_lazy_420600` sizes admit no change, `Ang16::Ang16` none,
`Ang16::operator-` -1..0, `operator+` -1..1, `PolarToCartesian_41FC20` 0..+2, `MaxAbsDistance_42A6B0`
-15..+5. Free (<= 40) callee sizes only matter through the cap, so only this function constrains them.

No source form found yet that gives the profile. With the inline physics helpers inlined before the cap
written as field writes (as the older source had them; same code), the remaining fit needs about 6 fewer
free sites (for example the `GetMaxSpeed_439F30() > speed_limit` comparisons and comparisons between the
22nd and 23rd sites), about +145 caller size and about +120 total before the first site. Ruled out:
other callee sizes, `Turn*`/`SetGoStraight` as field writes, `GetOppositeFace_42A660` or
`MultiplyByFix16_401CB0` written out, extra `Fix16` declarations, one or two extra charged sites, a
forced `Fix16()`, declaration order (no effect on frame slots: 4205 -> 4199 over 1500 orders).

A throwaway scaffold that forces the right decisions (padding, comparisons on `mValue`, forced `Fix16()`)
scores 4145 (skeleton 4, structure 1811) against 7610 for the plain source: the rest is frame layout
(0x140 vs 0x13C) and registers. Source changes that held up under the scaffold, kept in the WIP:
`Ang16::operator-` at the subtraction sites, the 9.6f helpers above, `GetOppositeFace_42A660`,
`kAng45.MultiplyByFix16_401CB0(...)`, `if (bOvertake == 1) { ... } else { ...; return; }` in both
`alongside_*` cases (block order), and the `PolarToCartesian` angles passed as temporaries (the original
gives each one its own slot: 5341 -> 4145). The `radius` sum as a temporary is also what the original
does (slot 0x84) but costs 8 bytes of frame until the other slots are right.

Later the same day, with exact tools instead of fits:

- **Per-site bounds.** For each `PolarToCartesian_41FC20` site, `s` needs `B0 >= 57 * sites_left + charged`
  and `m` needs `B0 <` the same (the logged budget is already after the site's own charge). Conflicting
  bounds localise the source difference: the original has at least 1 fewer site (or +29 charged) between
  the 8th and 12th sites, and exactly 6 fewer comparison sites in all between the 9th and 29th, one of them
  a `GetMaxSpeed_439F30() > speed_limit` in `alongside_left_8`. Which comparisons are written on `mValue`
  doesn't change a single byte, so any such set works.
- **9.6f via VC7.** Compiling our function with the 9.6f compiler (`Scripts/tu_harness/cl.sh -tc msvc7.0
  /O2 /Ob0 /G5 /GX`) and diffing against 9.6f proved: a fourth `Ang16` local set to `kAng0` at the top that
  holds the `ComputeShortestAngleDelta_4056C0` result before `> kAng12_677A2E` (the VC7 frame then equals
  9.6f's 0x178), `operator!=` returning `s32`, the inline helpers' bodies, and that `Ang16()` and
  `__forceinline` calls are visible in 9.6f only when not empty. 10.5 changed the heading block after 9.6f
  (`word + aim` there, `aim + word` in 9.6f).
- **Loads.** `Car* pCar = field_0_car;` at the steer probe (9.6f keeps the car in a register across
  calls) and a `Sprite*` local at the six other `set_xyz_lazy_420600(sprite->x + dx, ...)` calls give the
  target's car and sprite load counts exactly (100 and 76). `bOvertake` declared at function scope makes
  `alongside_right_9` identical. `maxCount` is `s16` (`movswl` before the compare).
- **Caller size.** Writing the 43 implicit tests as `!= 0` / `== 0` gives the same bytes and +106 caller
  nodes; about 74 are still missing. Dead code (`if (0) { ... }`) also counts, and its inline calls are
  sites, so it can't be ruled out.
- **Remaining.** With the budget emulated, the best variant scores 4525 (skeleton 2, 11 instructions more
  than the target). The rest is global register allocation (`pChase` gets `ebp` in the prologue, the target
  leaves it on the stack and gives it `ebx` in `alongside_left_8`) and the stack slot order.

## CarAI::UpdateStateMachine_44E560 (Oct 14): one compare from a match

Scores (`permuter_score`, 0 = match): master 5707, WIP source with the repo headers 3823 (4571 before the
asserts), WIP plus `Scripts/usm_44e560/experiment.patch` **186** with the stock compiler and **0** with a C2
patched at a single compare. The earlier sections' scaffold numbers used other scores and padding, don't compare them.

Toolchain: SP5/SP6 front ends give the same code as ours for all 494 CarAI functions; SP3/RTM break
matched ones (ManageTrafficCarDirection_448CE0). The C2 is the SP4 8799 of the Rich header. So the source
differs, not the compiler.

What decides the remaining code, in the order it was found (general rules in `docs/matching_quirks.md`):

- **Optimizer entry cap** (quirks: "Huge functions: C2 tracks 1024 optimizer entries"). Past entry 0x400 the
  global optimizer stops forward-substituting. The original has exactly 34-35 more entries than our source
  and no more front-end locals (cluster A below). Supplied by `s32 unused;` in `set_xyz_lazy_420600` and
  `Fix16::operator<` (1 scope marker per expansion, no node, no IL); `Car` physics helpers as in 9.6f
  give +34 too but break the inline budget at every helper size (5.1M combinations, best 11 decisions off).
- **`Fix16` operators.** Their `s32 value` locals cost 2 entries per expansion (~100 in this function), so
  `operator-/+/*` must have no named local, at the same front-end size (52/52/57; `operator+=` 36).
  `ApplyBlastDamage_541850` allows only all-local or all-no-local (`LLL`, `LNN`, `NNN`); `NNN` also needs
  `CanStepForward_54ECB0` (`s32 below_z` local) and `HandlePedCollision_548BD0` (`get_sprite_ptr_4338D0()`
  at the first `case 6` atan2). What the original had in place of the locals (5 nodes, no entries; an
  assert macro compiled out?) is open.
- **Cluster A** (first `PolarToCartesian_41FC20`'s `imul` operands): sine local id must be 0x800-0x82A
  (quirks: "Which operand C2 loads first"). Needs one function-scope `Sprite* pSprite;` and
  `CarPhysics* pPhysics;` instead of block locals, and no extra named locals (`s32 pursuers`,
  `Ang16 angle`: each moves the id block).
- **Cluster B** (`bOvertake`/`speed_limit` registers): `bOvertake = 0;` at the top of `alongside_right_9`'s
  `follow_target_ped_4` costs speed_limit 6 priority; `GetMaxSpeed_439F30() > speed_limit` (operator) at the
  left kill_ped compare and both right compares gives it back, and three later compares written on
  `.mValue` keep the inline cut.
- **Cluster E** (`movl $0xD` before the `0x30(%esi)` load): `if (target_dist < kFpTwo_677B98 &&
  !field_3C_seeking_road) { switch ... } else { ... }` instead of `if (!(...))`: it moves the in_front block
  after the switch in IL order, past the entry cap.
- **Cluster C** (steer-probe `Ang16` add): CSE number of `this+0x10` must be 1 mod 4. Only
  `3u < pChase->field_3C_block_counter` and `max_wanted_level - 1 != 0 ? 10 : 50` (left alongside site)
  give it without changing code, the second is not a believable spelling; both are in the patch, not in
  `Source/`.
- **Caller size**: the 58 missing front-end nodes are 29 compiled-out `assert()` statements (`<assert.h>`
  under `/DNDEBUG` expands to `((void)0)`: 2 nodes, no C2 entry, no code, placement neutral). The Fix16
  operators carry two asserts each for the same reason (their `s32 value` locals cost +5 nodes; the remaining
  +1 is a redundant `(s32)` cast). 10.5 and 9.6f have no active assert site at all (`FatalError_4A07C0` codes
  123/1095 unused in both), so every assert was compiled out in release.

**Last difference (cluster D)**: `if (pOwner != 0)` after `FindDriverInState_4748A0(choose_side_5, ...)` in
follow_behind. The original has `test %eax,%eax` and a block-local `xor %eax,%eax` for the owner's two zero
stores; ours shares one zero register (`xor %edx,%edx; cmp %edx,%eax`). C2's predicate 0x107129B0 makes the
0 a use of the constant-0 live range whenever the compared operand is a variable; it stays an immediate only
for a register value (a call result compared directly). `c2pred.py P644 644` forces that one compare and
gives 0, so nothing else differs. Not explained: about 230 spellings (casts, copies, inline wrappers, out
parameters, conditions with assignments or declarations, loops, `goto`, function-scope reuse, other
`FindDriverInState` sites sharing the variable), the four front ends, priority, multi-split and the cap all
leave the compare on the variable. C2 merges every copy of the call value into one symbol (pass at
10765a0c-10765a2d) before the predicate runs, and no matched function in the project shows the original's
pattern.

Oct 15 additions on D. (1) The compared operand must be a true IL temp: opdump of all 114 TUs shows no multi-use IL
temp, nothing reading EAX directly, and no `cmp` on a temp copied into a live range; 19 cast/arithmetic forms,
`register`, `const`, Yoda order, forceinline helpers with out-param/reference/bool all fold to the symbol before the
predicate; SP3 and Processor Pack C2 also give `cmp`. (2) Register allocator route: pieces come from a block-region
walk (0x107429ee after 0x1072366a: a block joins the region of its first predecessor that shares a free register,
0x10741891 cuts live ranges at region boundaries, a constant piece with fewer than 2 real uses is not coloured).
Forcing a region boundary between the compare block and the owner block gives 0, but with this block graph the
join can never fail (free registers are monotone along compare -> side test -> owner stores), whatever code is
elsewhere. (3) No natural site form changes the graph: single shared tail, bool flag, inline tail, inverted
branches, `break`, function scope; threading runs before allocation and dupB never duplicates here, so 9.6f's single
tail is a VC7 cross-jump. D stays open on both routes.

## Ped::CalcApproachPointNearTargetPed_4645B0 (0x4645B0): inline budget analysis (Oct 19, not matched)

Source left at the committed 257 form (per-site helpers). No natural form beats it; this section records why.

**Original's call pattern** (10.5 asm, 9.6f 0x436BF0 for the source shape): first branch `angle = rot; angle += kAng180`
with `Normalize_406C20` out of line (9.6f: `get_rotation_433A40` + `compound_add`); cases 0, 1, 4, 5, 6: both `+=`
call Normalize, both polar multiplies call `Multiply_408680`; case 2: `operator+` inline with its normalizing ctor out
of line (`AssignNormalized_409300`); case 3: polar then the bUnk `+=` (new in 10.5, 9.6f's case 3 has no bUnk block);
case 7: both Normalize out of line, sine multiply inline, cosine out of line; default: first `+=` fully inline,
second out of line, sine inline, cosine out of line; atan2 line: both `Fix16::operator-` inline; else branch: the
four `-=`/`+=` fully inline, polar with both multiplies out of line.

**Natural form** (9.6f shape: `PolarToCartesian_41FC20` at every site, `angle += k`, case 2 `angle = kAng180 + angle`,
first branch as in 9.6f, `pTarget->get_cam_x()/get_cam_y()` as 9.6f calls them). Caller size 1212 on a stripped copy
(`inl.sh` compiles the file as is, and `WIP_IMPLEMENTED` adds 32 nodes: 1244). Site table, nested budget =
(budget - size) / sites_left:

| site | callee (size) | budget | left | nested | ours | original |
|---|---|---|---|---|---|---|
| first `+=` | AS 41 / Normalize 67 | 2424 | 58 | 41 | N out | N out |
| c0, c1 `+=` x2 | AS / Normalize | 2383..2194 | 55..49 | 42..43 | out | out |
| c0, c1 polar | P 66 / op* 57 x2 | 2301, 2153 | 53, 48 | 42, 43 | out, out | out, out |
| c2 `kAng180 + angle` | op+ 54 / ctor 44 | 2087 | 45 | **45** | **ctor inline** | ctor out (needs <= 43) |
| c2..c6 `+=`, polars | | 1989..1397 | 44..24 | 44..55 | out | out |
| c7 `+=` x2, polar | | 1331, 1290, 1249 | 21, 20, 19 | 61, 62, 62 | out, out, sin in | same |
| default `+=` x2 | | 1126, 1018 | 16, 15 | 67, 65 | in, out | in, out |
| default polar | | 977 | 14 | 65 | sin in | sin in |
| atan2 `-` x2 | op- 52 | 854, 802 | 10, 8 | | in | in |
| else `-=`/`+=` x4 | | 750..426 | 7..4 | 101..96 | in | in |
| else polar | | 318 | 3 | **84** | **sin in** | both out (needs <= 56) |

So the natural form is two decisions off (score 874; 758 with `field_40_rotation` instead of the getter in the first
branch, which removes the 0xC temp there). The default case sits exactly on its edge (nested 67).

**Why no caller size or free site fixes it** (`inlsim` model, checked against `inl.sh`): with k = sites from the
default's first `+=` to the end, that `+=` needs budget B in [41 + 67k, 82 + 67k) (inline, then the second one out).
The else chain needs, at the first else `-=`, B0 in [633, 669) (all four Normalize inline and the polar out of line,
7 sites left), and B0 = B - 376 (charges of the default case and the two subtractions). With the two getters k = 16:
B0 in [737, 778), about 100 too high, whatever the caller size; free sites after the else polar move both windows
together. Exhaustive search over caller size, free sites in every segment (cases 2-7, default, atan2 line, else switch,
after the else polar), default position, else-first order, and callee sizes (AS 36-60, P 56-90, op- 44-66, op+ 50-120)
finds no solution with getters. With field access for the target cam (k = 14) the windows meet, and then the
original needs one of:
- caller size 1132..1136 (ours 1204 with fields, stripped), or
- one free site after the else polar, one or more in cases 2-7, size 1165..1170, or
- two free sites after the else polar, one or more in cases 2-7, size 1199..1203.

A scaffold with field access, two unused `Fix16` locals after the else adds, one in a `case 4` block and four code
statements deleted to reach 1203 gives exactly the original's pattern (validated with `inl.sh`), but scores 854: the
extra locals move `push %ebp` to the switch head and shift slots. None of the three options has a natural source:
size-neutral spellings found give at most -13 (single `if` for the group check -5, `field_40_rotation` -6,
`field_200_id` -2), a `Fix16` local costs 11 nodes, a getter statement 12, `const` globals 0, `Ped* pLeader` /
`Ped* pTarget` locals about 0. 9.6f keeps the leader and the target in `edi` across calls, so the source probably
has those two locals; they do not change the budget.

Measured forms (permuter_score, stripped): natural with getters 874; + `field_40_rotation` 758; + `Ped* pLeader` 874;
+ single group `if` 901; fields 1240; fields + `pTarget` 1206 nodes, same decisions. Open: the source of about 70
missing front-end nodes (or the extra free sites) between the 9.6f-shaped source and the original.

**Round 2 (Oct 19, not matched).** Source left at the committed 257 form. Small TU copy of the function, `inl.sh -a`
on stripped copies, `inlsim` searches over caller size, extra free sites per segment and callee sizes.

- Free sites: `Fix16::operator+=` is free (36, two compiled-out asserts), so each `field_1C4/1C8 += vec` is a free
  site; so are the three local ctors, `operator>`/`operator==` (33), `get_rotation_433A40` (32), `get_id` (24) and
  `get_cam_x/y` (34). Round 1's windows already counted them. Segments for extra free sites: before the case 2
  `operator+` (no effect), cases 2-7 (A), default (B), atan2 (C), else before its polar (D), after the else polar (E).
  Only these combinations work: none extra at size 1132..1136; A >= 1 with E = 1, 2, 3 at about +33 nodes per E site.
  B, C or D sites never work, nor uniform extra or missing sites per case, nor a per-block `Fix16 vec_x, vec_y`
  (no window at all), nor `angle = angle - k` in the else (the ctor level halves the nested budget), nor the atan2
  statement after the else branch. No pair of callee size changes within +-10 (AS, Normalize, polar, op*, op+, op-)
  gives a window near the natural size.
- Node prices measured on the caller: `{}` around a single statement +2 (so the brace style of the bUnk blocks
  matters), `angle += k;` 10, `field_1C4 += vec;` 13, polar call 12, bUnk block 25, `x = y;` 5, `break;` 1,
  atan2 statement 63 (fields), `if (bUnk) angle += k; radius = bUnk ? a : b;` 3 less than the if/else with braces
  and the same code (C2 merges the two tests), `return;` after the atan2 instead of the `else` block -5,
  `Ped* pTarget` local -7 but it lives in `ebp` and changes the code, `bool` or `u8` bUnk and `= 0`/`= false` 0.
- The atan2 code settles getters vs fields: the original loads the target's cam into a register and subtracts it
  (`mov 0x1ac(%eax),%ecx; sub %ecx,%edx`), which is what `get_cam_x()`/`get_cam_y()` compile to; fields give
  `sub 0x1ac(%eax),%edx`. Same for the first branch (`mov 0x40(%eax),%ax; add %ax,%cx`: a getter temp). So the
  source has the 9.6f getters, which put two free sites in segment C, and with free getters no caller size works.
- With getters the model has exactly one way out: about 70..106 more budget charged by the atan2 statement, with
  no extra site. Both getters charged at 41..53 nodes give a window at caller size 1184..1185 (up to 1190..1203
  with one more free site in cases 2-7, depending on the getter size), and the 9.6f-shaped source with getters is
  then only one decision off (case 2's ctor inline), at 1212. `Fix16 x = field_1AC_cam.x; return x;` or
  `return Fix16(field_1AC_cam.x);` make the getter 41, but a full build with either breaks 14 matched functions
  (3397/3411: `FindBestTargetPed_466BF0`, `UpdateChase_44E0C0`, `dual_pistol_5DDA70`, ...), so the shared getters
  are free in 10.5. The extra charge has to come from something specific to this statement that is still unknown.
- Natural sizes with getters (stripped): 9.6f shape 1212; + single group `if` 1205; + no braces on the `else`
  of cases 4-7/default 1195; + ternary instead 1190; + `return` form 1185-1190.
- Scaffolds that reproduce the exact inline pattern (dead getter statements as free sites) score 636: `push %ebp`
  lands at the switch head instead of inside case 3 for every natural-form variant tried, while the committed
  per-site helper form keeps it in case 3. That is a second open difference once the pattern is right.

**Round 3 (Oct 19, not matched).** Source left at the committed 257 form. All results on the real compiler
(`inl.sh` on a small TU holding the stripped function, scored with `permuter_score.py`).

- Caller size scan, natural getters form, every size from 1104 to about 1350 (step 1 node: `{}` pairs, plus
  removals of non-site statements below 1212), with extra free sites (`Fix16` locals) in case 4 (A) and after the
  else adds (E). Ranges where at most one decision is off (site index in the target signature: 7 case 2 ctor, 23
  case 7 polar, 24 default first `+=`, 33 else polar):

  | A, E | best sizes | wrong decisions |
  |---|---|---|
  | 0, 0 | 1184-1185 | else polar |
  | 1, 0 / 2, 0 / 3, 0 | 1184-1203 | else polar |
  | 0, 1 | none | always 2 or more |
  | 0, 2 | 1137-1144 | case 7 polar, default `+=` (else polar right) |
  | 1, 1 | 1217-1229 | else polar |
  | 1, 2 | 1141-1144 / 1251 | case 7 + default / else polar |

  The full pattern is never reached: the model's negative claim holds on the real compiler. The same scan with
  field access in the atan2 statement does reach it (A 1, E 2, sizes 1199-1203), as round 1 predicted. Natural
  source at 1185 (single group `if`, ternary radius, `return` after the atan2) is one decision off (else polar),
  score 749.
- Store sinking: `radius = kFpThreeEighths; if (bUnk) {...}` in cases 4-7 and default is not sunk into an else
  arm (`radius` is address-taken, the first store stays before the test), so the code differs from the original's
  if/else. It is 30 nodes smaller (1182) and its size windows are the natural ones shifted, nothing new (scored 570
  only because case 2's ctor goes out of line at that size).
- bUnk block as a file-local inline helper: the natural body is 42 nodes (charged, not free), and its nested
  `angle += k` gets `budget / sites_left` = 40 at case 0, so the whole `operator+=` is called out of line there. A
  40-node spelling (comma expression) is free, but the free sites it adds in cases 0-3 give exactly the windows of
  the natural form (same scan, same table row 0, 0); used in every case (after the sunk store), its nested `+=` goes
  fully out of line in cases 0-2.
- `push %ebp`: every natural getters form keeps it in case 3, as the original does (with or without extra free
  sites). It moves to the switch head only when the atan2 statement uses field access, so round 2's scaffolds
  (fields or dead getter statements) caused it; it is not an independent difference.
- New lead, first branch: `angle = rot; angle += kAng180` compiles to the original's `mov k,%cx; add %ax,%cx` only
  when `kAng180_6785A6` is not defined in the same TU; `DEFINE_GLOBAL(_INIT)` of it in Ped.cpp (with or without the
  initialiser) gives the 0xC getter temp in the natural forms and in the committed form alike. The committed
  per-site form with that first branch and unbraced `else radius = kFpThreeEighths_67878C;` in cases 4-7/default
  (1201 nodes) scores 0 in a TU where the global is extern, 299 in Ped.cpp. Not usable as is (per-site helpers);
  the global's definition may belong to another TU in the original (compare STORE_CAR_INFO_509180's linkage lever).
- Follow-up on that lead, in the real Ped.cpp: `EXTERN_GLOBAL(Ang16, kAng180_6785A6)` at the top and its
  `DEFINE_GLOBAL_INIT` moved after the last function changes nothing (committed form 257, the per-site form above
  299, natural 749, same as with the definition in place): C2 sees the TU's definition whatever its position, so
  definition order is not a lever. The natural form is 749 both with the global extern (small TU) and defined, at
  1185 nodes with one decision off (else polar), and keeps the 0xC first-branch temp in both: there the temp comes
  from case 2's `kAng180_6785A6 + angle` (member `operator+` or `Add_ool`, `this` bound to the global); the same
  source with case 2 through a free function `f(const Ang16& a, const Ang16& b)` has no temp (496). So the
  per-site helpers are still needed for the else polar, and the first branch is not fixed by the extern alone.

**Round 4 (Oct 19, not matched).** Source left at the committed 257 form. Two structural changes that move sites
between segments, on the round 3 small TU (stripped copies, `inl.sh -a`, `permuter_score.py`).

- Lever 1, atan2 statement after the if/else behind a flag (`if (bStopped) { switch } else { ... }` then
  `if (bStopped) field_130 = atan2(...)`): the getters and both `operator-` move after the else polar. `inlsim`
  with the sites reordered, scanned over caller size 1050..1400 and 0..3 extra free sites in cases 2-7, default,
  between the switch and the else, in the else, after the else polar and after the atan2, finds no window with
  getters. Exact reason (inl.sh log at 1208): the else chain runs with 11..7 sites left, so its four Normalize need
  B0 >= 778, 819, 860, 901 (B0 = budget at the first else `-=`) and the polar out of line needs
  (B0 - 432 - 66) / 7 <= 56, B0 <= 890: an 11 node conflict whatever the caller size, and extra free sites after
  the polar widen it (67 per site on the adds, 57 on the polar). Without getter sites (n = 5 at the polar) the
  windows meet, but only with exactly one free site between the then switch and the else adds, at 1150..1154.
- Lever 1 on the real compiler (getters, `u8`/`bool` alike): a flag computed from the compare
  (`u8 bStopped = vel == kFpZero`) keeps `sete; test; je` (1206-1208 nodes, score 1312); a flag set in the
  then arm (`bStopped = false; if (vel == kFpZero) { bStopped = true; ... }`) is threaded away and gives the
  original's layout (one `jne` to the else, atan2 after the cases, two `ret`), 1208 nodes, score 962. Pattern as
  the model predicts: case 2 ctor inline, 3rd else Normalize out, else polar sine inline. The `Fix16 dx/dy`
  spelling (x first) keeps that pattern (1212, 962).
- Lever 2, `Fix16 tx = pTarget->field_1AC_cam.x; Fix16 ty = ...;` before the atan2: no site, +7 each, and it
  does give the register form `mov 0x1ac(%eax),%ecx; sub %ecx,%edx` (copying x first; y first loads y first),
  with the `0x1b0(%eax)` load scheduled one instruction earlier than the original. In the return form it is 1191
  nodes, score 961; its windows are the field-access ones (1132..1136, or a free site in cases 2-7/default with one
  after the else polar at 1165..1170 or two at 1199..1203), 55 nodes or two sites away. Levers 1 + 2 together:
  1214 nodes, score 1068, needs the C site above and -60 nodes.
- Diagnostic scaffold (lever 2, dead `Fix16` locals in the default and after the else adds, 1224 nodes): all
  decisions right except case 2's ctor (inline), score 650, below the best natural 749 even with the 0xC first
  branch temp. It shows a second window at 1221..1225 that is off only by case 2: case 2's `kAng180 + angle` ctor
  goes inline from 1186 nodes in the best natural form and from 1208 in the scaffold, which caps the caller size.

**Round 5 (Oct 19, not matched).** Source left at the committed 257 form. Lever tested: the source order of the
switch cases, since the inline walker visits case bodies in source order while the jump table is by value.

- Layout rule (probe with cases written 2, 0, default, 1, 3, then default, 2, 0, 3, 1): VC6 lays out jump table case
  bodies in source order, and puts the default body last whatever its source position. The original's table at
  0x464E80 points to bodies in ascending address order 0, 1, 2, ..., 7 with the default after case 7, so its source
  has cases 0..7 in value order; only the default's source position is left free.
- Default position scan (`inlsim` on the lever 2 log, round 4's `Fix16 tx/ty` copies, default block moved before
  each case, 0..2 extra free sites in case 3, the default, the else before its polar and after it, sizes
  1080..1320): only "default last" reaches the pattern, with exactly round 4's windows (1132..1136, 1165..1170,
  1199..1203). Any earlier position leaves the default's first `+=` out of line (best: 1 off before case 7, 2 off
  elsewhere), because it needs the large nested budget of the end of the walk. Checked on the real compiler: with
  the default before case 7 the decisions follow walk position (case 7 gets `Ai Ai`, the default `Ao Ao`), score
  1063; default before case 0 or case 2, 1300. So moving case 2's budget by source order is impossible, and its
  ctor still caps the caller size.
- Natural free sites before the else polar (`Fix16 dx; Fix16 dy;` in the else block, used as the polar's outputs):
  1213 nodes, three decisions off (case 2 ctor inline, fourth else Normalize out, else polar sine inline), score
  707, the best natural score so far. The model with these two sites never reaches the pattern at any size or
  extra free site count: the else polar keeps its sine inline everywhere (best: 2 off at 1165, 1184, 1221).
- Open as before: the original needs 55..59 fewer nodes than the natural lever 2 form (1191), or free sites after
  the else polar that no natural spelling provides.

**Round 6 (coordinator + 4 parallel workers): 257 (per-site helpers) -> 156 natural, the then-branch byte-exact.**
- H1 (VC7 witness): our natural 9.6f-shape source compiled with VC7 scores 0 against 9.6f 0x436BF0 once case 2 is
  written `angle = angle + kAng180_6785A6` (9.6f calls `angle_plus` with `this` = angle; `kAng180 + angle` was 378).
  In VC6 that spelling removes the first branch's 0xC temp (874 -> 723) with no change in nodes or sites. VC7 also
  rejects the ternary radius (337), store sinking (285), `Fix16 tx/ty` copies (249), `pTarget` at the top (438),
  `field_40_rotation` (36) and confirms the getters, the braced if/else and the bUnk statement order; 9.6f has no
  hidden local or temporary (frame 0x14: angle, radius, vec_x, vec_y, one shared Ang16 temp). VC7 does not see dead
  code, so it cannot reveal dead nodes or sites. The remaining 0xC temp in Ped.cpp comes from the in-TU definition
  of `kAng180_6785A6` (any definition form: init, dynamic init, static); with the definition in another TU the
  temp is gone. Its 10.5 initialiser 0x45FCB0 sits between `Mugger_AI_45F360` and `CarThief_AI_45FF60`, which
  suggests the original Ped code was more than one TU; the definition now lives in Char_Pool.cpp (every other user
  compiles identically, full build green).
- H2 (node accounting, probe-measured): the ternary radius does NOT give the same code as the if/else (it selects
  an address), so the earlier "ternary -3" scores measured wrong code; braces, `else` without braces and the comma
  form give identical code (+20 / +10 / 0). Per-construct prices: `case N:` 3, `break` 1, `if (bUnk)` 8,
  `angle += k` 10, `radius = k` 5, polar 12, `field += vec` 13, case 2 15, each velocity test 26, group condition
  50, atan2 47. Getters floor 1165; at 1184..1185 only the else polar is wrong (score 156: `g3`, braces everywhere
  except `if (bUnk) angle += k, radius = 3/4; else radius = 3/8;` in cases 4-7/default); 1171..1183 gives 221,
  1186+ gives 780 (case 2 ctor goes inline). Simulation with 0..2 free sites at any position and sizes 1050..1350
  never gives the full pattern.
- H3 (free sites after the else polar): measured every construct there; none that keeps the code and 9.6f adds a
  site (`(void)`, `Fix16&` refs, functional casts, `return;` are not sites; `x = x + v` and `Add` replace the `+=`
  site with a charged one). Only setters (`SetMoveTargetX(field + vec)`) add sites without changing the final
  code, and they reproduce the exact pattern in a diagnostic, but 9.6f calls `Fix16::operator+=` directly there.
  Fix16/Ang16 have no user copy ctor or `operator=(const T&)`, so copies are never sites.
- H4 (permuter, about 9800 compiles): nothing below the base with the code intact; the only pattern gains come
  from the known dead-site mechanisms (a value-returning getter as `+=` target, dead temporaries).
- Charged `Fix16::operator+=` (41..50 nodes) is excluded by both H2 and H4: all 20 `+=` sites get charged and the
  budget is exhausted before the default (1276..1646).
- What is left: at 1184..1185 nodes with getters, the else polar's nested budget is (B - 66) / 3 = 84 and must be
  <= 56, i.e. about 70..106 more charge between the default's first `+=` and the else chain with no extra site.
  No natural construct found supplies it; the setter diagnostic shows the compiler can produce the pattern.

**Round 7 (coordinator + 5 workers, after the 156 form): the last decision is closed on every legitimate route.**
The else polar needs its nested budget (B - 66) / 3 <= 56 (ours 84 at 1184..1185 nodes), i.e. +70..+107 charge
between the default's second `+=` and the else polar with no extra site, or a charged extra site above 136 plus a
free site in cases 3-7, or two fewer sites after the default. Results:
- T1 (window model, verified against inl.sh from 1150 to 1240 nodes): pure charge 70..107 works only after the
  default's second `+=`; one or two charged sites alone never work (k grows by 67 per site while the case 2 ctor caps
  the size at 1185, +22 per free site after case 2); a charged site >= 136 plus a free site works at 1217..1229; the
  "exchange" (one `.mValue` raw add in the default, k 16 -> 15, plus one charged dead Fix16 site) works at 1184..1185.
  On the real compiler the exchange gives SCORE 0 on Ped.cpp (`Fix16 unused;` in the default, one raw add, a dead
  `Fix16::Abs(radius);` after the atan2 line, comma forms in cases 0-3; 1197 nodes), proving the pattern is reachable;
  it is padding (unused local, dead Abs, asymmetric raw add) and is not committed. Dead `MaxAbsDistance` (326) and dead
  `Ang16 +=` (258) leave calls or Normalize code behind.
- T2 (callee sizes, modelled, then checked on the real compiler and on the objects of all 112 TUs): only four
  callees give the pattern alone and all break other matches: op- 87..105 (op- 54 already changes 9 MATCH, 90 changes
  61), getters 41..53 (14), `Fix16(s32,u8)` and sine/cosine (wrong decisions elsewhere in this function). AS alone at
  45..55 never works (it is also charged at the 16 `+=` before the default, which moves that window); P, op*, op+
  alone never. Pairs: AS +3..+8 with Normalize -5..-8, Normalize -5..-7 with P +7..+15, Normalize -1..-4 with op-
  +24..+30. Normalize 65/63 changes ManageTrafficCarDirection_448CE0, 61 changes 3 matches, 59 six (one shared
  Normalize: 9.6f's ctor, += and -= all call 0x401C10). AS 47/49/51 and P 68 change no other match, AS 53 one, P 72
  two, op* 59 thirteen. AS 47 + Normalize 61 scores 0 on Ped.cpp at the cost of ManageTrafficCarDirection,
  HandleGenericCollision_54A530 and GetNextRotationToward_550F60: net loss, not applied.
- T3 (directives): `#pragma inline_depth` acts per call site (0 puts the polar out of line, 1/2/255 nothing),
  `inline_recursion`/`auto_inline` nothing, `__forceinline` only removes charge (494..2380). Excluded.
- T4 (fewer sites, identical code): `field_1C4_move_target_x.mValue += vec_x.mValue;` in the default is byte-identical
  and removes free sites (k 14 at 1183: else polar right, case 2 ctor and case 6 sine wrong, 643; floor 1168 with
  the known savings, windows 1132..1136 or 1165..1170 with two free sites). Refuted by VC7 against 9.6f: the raw adds
  score 94 and `field_200_id` 355 where the natural form scores 0, so 9.6f calls `operator+=` and the getters there.
- T5 (plausible dead code): VC6 deletes a dead Fix16 op-/op*/Abs (charge kept, no code) but never anything through
  Normalize, and a dead `MaxAbsDistance` keeps its out-of-line calls; VC7 deletes the same dead calls, so 9.6f cannot
  confirm or exclude dead code. With getters no combination of dead Fix16 sites has a window; with the (refuted) local
  copies, windows exist but need 35..56 fewer nodes than the real forms.
Conclusion: the function matches only with padding or with a shared-header size change that loses matches
elsewhere. The committed natural form (156, then-branch byte-exact) stays WIP.

**Matched with a reconstructed dead statement (Oct 19).** The project owner accepted a documented reconstruction
after round 7. The committed form is the 156 natural form plus three spellings, scored 0 on Ped.cpp and verified by
the full build (1184 caller nodes, `inl.sh` on the committed file):
- `bUnk = true, field_264_killer_id_timer = 50;` for the group `if` and `angle += kAng180_6785A6, radius =
  kFpThreeQuarters_678794;` in the bUnk blocks of cases 0-3 (comma forms, same code as the braced blocks). They
  only lower the caller size: -2 and -8 nodes. Case 2's `operator+` gets budget 2031 with 45 sites left, nested 43,
  so its normalizing ctor (44) stays out of line; at 1186 nodes it goes inline (score 636). Round 7's `Fix16 unused;`
  in the default (a free site that lifted that cap by about 22 nodes) is no longer needed.
- `field_1C4_move_target_x.mValue += vec_x.mValue;` for the default's first target add (same bytes as
  `Fix16::operator+=`): one free site fewer after the default's first `+=`, so k goes from 16 to 15. With both adds
  written `+=` (and the dead Abs at any placement) the score is 262: the window model needs k to drop by one.
- `Fix16::Abs(radius);` after the atan2 line, dead: VC6 deletes its code, but the inline walker charges it (57,
  plus its nested `operator-` 42, one site). With the raw add this exchanges a free site for a charged one: the
  default's first `+=` keeps nested 67 (Normalize inline, the second one out at 64), and the else polar gets budget
  207 with 3 sites left, nested 47 <= 56, so both multiplies go out of line as in the original. The same Abs also
  gives 0 at the start of the else branch, just before the else polar, or as `Fix16::Abs(vec_x)`.

The Abs is not claimed to be the original line: the original must have had some computation between the default
and the else polar that the compiler removed, charged about 70..107 nodes in one site (rounds 6 and 7). If another
build (a later 9.6f-like build, a debug build, a PDB) ever shows that line, replace the Abs with it; if it also
shows the default's adds, or one free site fewer elsewhere after the default's first `+=`, restore
`field_1C4_move_target_x += vec_x;` and check the case 2 cap again (the size must stay at 1184..1185 or below
with the windows of round 7).
## ScriptThread::SCRCMD_STORE_CAR_INFO_509180 (Oct 19): matched (80 -> 0)

The fix is not in the function: `gStoredCar_6F7560` has internal linkage (`static`) in the original. With it, the
true shape (else branch stores `gStoredCar`, then reloads `pParam2->field_8_car` for the id, `Reassign(8)` on the
forwarded `gStoredCar`) scores 0. No spelling change was needed; `has_car_403B80()`/`get_car_416B60()` (as 9.6f
calls them) and the open-coded `field_16C_car` both give 0.

- Found with the 9.6f oracle. 9.6f 0x4790F0 has no row in `og_function_data_v96f.csv`; it ends at 0x4792A4 and was
  added to the local `target_96f.json` by hand. VC7 (`Scripts/compile_vc7.sh`) on our source scored 201 (191 with
  the getters), and two things in 9.6f looked like extra locals: `gStoredCar` loaded once into esi for
  SetDriverPedType/IsDeactivated/MarkForDespawn, and no reload of `pParam2->field_8_car` after the `gStoredCar`
  store. Real locals there make VC6 drop the 10.5 reloads (90), so they are not the source. `/Ow` reproduces both
  (140, the rest is the GetBasePointer register use, an inline in 9.6f), but it breaks matched miss2 functions
  against 9.6f (MissionFailOnArrest 0 -> 26, Next 0 -> 16), so the 9.6f TU was not built with it. A `static`
  `gStoredCar`/`gStoredCarId` gives the same 140 with plain flags: VC7 knows a static's address is not stored
  anywhere it cannot see, so field stores do not alias it. Every instruction then matches 9.6f in order, with
  only round-robin register differences.
- In VC6 only `gStoredCar` matters: `static Car*` gives 0, `static s32 gStoredCarId` alone 80. Not it: a
  non-static definition in the TU, with or without dllexport (80), an anonymous namespace (80), a `static Car*&`
  to the extern (143). Taking the static's address (`GLOBAL()` or `&`) still gives 0. priolog: a static is
  symbol kind 8 (`k=000a0008`), an extern global kind 7. The kind-8 variable gets nine webs where the global got
  five, the extra ones in the despawn blocks. That lowers pParam2 from 7 to 4 (below the zero constant at 7),
  which gives (A), and the constant 3 rises from 7 to 14 and takes ecx, which gives (B). This fits MrSapps' note
  that extra live ranges in those blocks lower pParam2.
- Repo change: all four users of `gStoredCar` (10.5 references at 0x502DC0, 0x509180, 0x512CE0, 0x5130E0, all
  in the range of one original miss2 source file that also holds 0x503080) have to share one TU. `gStoredCar` is
  now a `static` in `ScriptManager.cpp` (no `EXTERN_GLOBAL`), and `MissionCleanupList::MissionCleanUp_502DC0` and
  `SCRCMD_STORE_CAR_INFO_509180` moved there. The other users still match. Like the existing function-local
  statics, the DLL builds no longer map it to the exe's 0x6F7560; all of its users are reimplemented.
## Map_0x370::IsMoveOntoSlopeTileBlocked_4E0130 (Oct 19): matched (476 -> 0)

Start: `permuter_score` 476, not near26's 290. Bisecting showed the regression came from 6fe7c06d (slope helpers
become macros): with the inline `is_gradient_slope(u8&)` the function had 26 `GetEffectiveBlock_4DFE60` calls like
the original, with the macro 25 (the right case's third lookup cross-jumped into the left case, the up case's
below-block code no longer jumped into the down case's copy). Three source changes, each checked on the real function:

- The four below-block tests `if (!IS_GRADIENT_SLOPE(pBelow->...))` are `if (IS_GRADIENT_SLOPE(...) == false)`
  (476 -> 290, 26 calls). Replacing only these four sites by a bool inline also gives 290; any three of them do
  not (360-514). Every form that turns the `&&` into a value works (`== false`, `!= 0` on the `!`, a bool local,
  `? true : false`); open-coded `<= 0 || >= 0xB4` and an inverted `if (IS_GRADIENT_SLOPE) {...} return false;`
  stay at 442-476.
- The first block (near26/near28's 2-byte diff): the first lookup goes into `pNext`, copied into `pBlock`, and the
  base slope is read through `pNext` (also reused for the `z - 1` lookup of the else arm). 290 -> 2.
  railcnt: 276 blocks at colour time, so the region walk. The call block has no free register (`@M used=1de
  avail=0`), so the then-block always starts its own region and pBlock's piece there is a reload; no priority or
  block-count change can join it to the def block. Forcing the carve (C2 patched at 0x10742a0c, `jb` -> `jmp`)
  does give `{def, then}` but moves everything else (926). With a separate variable the then-block's use is its
  own short web, coloured eax like the else arm's block pointer, and the cases keep the spilled pBlock.
  Found with VC7 (`Scripts/compile_vc7.sh`, 1 s per compile, a copy of Source/ next to the variant, compared with
  objdump of 9.6f 0x4656D0): 9.6f has the same first block as 10.5, and VC7 reproduces our reload for our source,
  so it is a source property. Of ten top-block spellings only `pNext = Get(); pBlock = pNext; if (pNext)` gives
  9.6f's first block. Not it: pBelow/pNext/pBlockBelow for the else arm only, `if ((pBlock = ...) != 0)`, a
  joined `if (!pBase && z > 0) pBase = ...; if (pBase)` (one shared slope block), `pBlock` address-taken.
  VC7's later block layout differs from 9.6f for every spelling (cross-jumping), so only the first block is usable
  as an oracle there.
- Down case: `if (pBlock->field_6_bottom & 0x400) break;` sits after `if (pSlope) {...}`, not inside it (the
  original's null-pSlope `je` goes to the wall check). 2 -> 0. The up case keeps it inside.

Full build in the worktree: `[3412/3412] funcs OK`.

## Frontend::ChangeMenuPage_4B3170 (Oct 19): duplicated tails and the alias rule, 8 unchanged

Still only the `saved_main_stage` (S) / `saved_is_bonus` (B) byte slot swap. Nothing kept in Source/.

- **Alias rule (scheduler location bits): does not apply.** `alog` on the function: the `this` base has 20
  distinct (offset, size) locations, under the 31 that get their own bit, so no chaining. S and B are plain
  stack symbols (kind 2), not per-base location entries, and the frame walk runs before the scheduler, so the
  rule cannot change the slot list here.
- **Duplicated tails at the `stage_idx` join** (the if/else for `stage_idx = 0/1` with statements copied into
  both arms; the second FlowOpts cross-jumps them back, every copy counts in the walk). Code is identical to the
  target in all of them; only the slots move. Counts from reflog, 1-byte list order, score:
  - `game_mode = Get()` only in the arms: game_mode 3, S 2, order unchanged (bc, bsi, B, S), 76.
  - game_mode + S (near31's x1): game_mode 4, S 3 reached at the not-bonus load, bsi 3 reached at the compare:
    bc, S, bsi, B, 54.
  - x1 with the multiplayer `game_mode_2` folded into `game_mode` (one function-scope `u8`, 7 refs): game_mode
    lands on 0x2C again, **14**. Left: S/bsi at 0x1F/0x1E (S before bsi) and the AREA_COMPLETE `lea 0x1EB51` temp
    at 0x30 instead of 0x2C (with a block-local game_mode_2 the temp shares its slot, with one variable it doesn't).
  - game_mode + bonus_count: bc 10, game_mode 4, 58. game_mode + bc + S: S 3, 211. All four reads in the arms:
    B 3 reached at the B test, order bc, B, bsi, 275.
  - A `bonus_stage_idx = 0;` added to the copied tail is a dead store and is gone before the frame pass (14).
  - The whole block copied into the AREA_COMPLETE arm (`stage_idx = 1; ...`) and a DEAD/QUIT arm: the AREA copy is
    constant-folded (stage_idx known) and never merges, 625.
- Why the tail lever can't finish it: with a single copy at frame time the layout is the reverse postorder, the
  not-bonus arm always follows the B test, so S's region-entry load is always walked after B's test load. A tail
  copy of S's store gives S 3 reached at that load, and bsi only reaches 3 at the compare after it; bsi's refs
  live in the IsBonusStage arms, which can only be inside a copied tail together with B's store (B 3 at the test,
  ahead of S). So the target order (bc, bsi, S, B) is out of reach for every duplicated-tail form.
- **9.6f says the original has one copy.** `compile_vc7.sh` on the current source gives 9.6f's `movb $1,0x1c;
  jmp <GetPlySlotIdx call>` at the end of the AREA_COMPLETE block, and VC7 does NOT cross-jump the x1 tails (the
  AREA arm keeps its own call and loads). So the original's extra frame-walk reference of S (or missing one of B)
  is not a source-level duplicate of the read block. (`add_96f_target.py 0x4b3170=0x4587b0` adds the 9.6f target;
  VC7's register rotation in the read block still differs from 9.6f's, untried.)
- Other notes: the final code has one more `stage_idx` ref than the walk because dupB copies the 2-instruction
  `mov $1,stage_idx; jmp` block into the AREA_COMPLETE end and leaves the original in place as dead code (it is in
  the target too).

## `Frontend::ChangeMenuPage_4B3170` (Oct 19, round 6): 8 -> 0 (MATCH) through the 9.6f build

Four hypotheses ran in parallel (VC7 witness, variable identity, references elsewhere, permuter). The permuter
(4361 compiles, all 48 passes on the read block) found nothing below 8 that keeps S in a 1-byte slot (merging S
into `opponent_idx` gives 4 but moves it to a 4-byte slot). The VC7 witness did it:
- Compile the function with `Scripts/compile_vc7.sh` and score it against 9.6f 0x4587B0 (`permuter_score.py --96f`,
  target added with `add_96f_target.py 0x4b3170=0x4587b0`). The read block's register rotation differed from 9.6f
  because of the CREDITS block above it: 9.6f builds `field_1EB34_credits_ypos` from a `Fix16(410)` temporary
  (ctor call 0x401AF0, also the 4 extra frame bytes there), stored after `scroll_timer`. With
  `field_1EB30_credits_scroll_timer = 0; field_1EB34_credits_ypos = Fix16(410);` the read block is 0 in registers.
- VC7 packs locals by lifetime, so its slot sharing exposes the variable set: AREA_COMPLETE uses `main_stage_idx`
  (not the option index) followed by `bonus_stage_idx = 0` (kept by 9.6f, a dead store in VC6); BONUS_AREA calls
  `DecodeStage(GetStage(), &main_stage_idx, &bonus_stage_idx)`; the read block decodes into its own
  `saved_bonus_code`, not AREA's `bonus_count`; the option index (`option_idx`) is only that; MULTIPLAYER has its
  own `num_players`. All five are needed for VC7 to match 9.6f (whole function 704 -> 227, read block 58 -> 0;
  the remaining 227 are member offsets and code changes between the versions).
- In VC6 the walk positions and the 1-byte list order do not change (B still reaches 2 before S), yet S lands at
  0x2A: the old 4-byte `stage_idx` (16 refs) is now three locals (`main_stage_idx` 5, `option_idx` 4,
  `num_players` 7) sharing 0x14, which changes how the byte granules are packed. The lever was the 4-byte slot
  stacking, not the 1-byte list. Variants without `saved_bonus_code` or without `bonus_stage_idx = 0` also give 0;
  the full form is kept because it is the one that reproduces 9.6f.
- Correction to the frame-pass notes: three function-scope locals without their address taken
  (`main_stage_idx`, `option_idx`, `num_players`) do share slot 0x14 here; the "two function-scope locals never
  share" probe only covered address-taken locals.
- Why the split of `stage_idx` moved S and B (worker H3): slot addresses are not the list order. Slots are created
  by walking the list (each local tries the existing slots from the last created to the first, joins the first
  non-interfering one of at most twice its size, lifetimes are real, not lexical), then, when the frame exceeds
  0x80 bytes, sorted by a K&R quicksort (middle pivot, strict `>`, unstable) on the decreasing key
  `refs * 1000 / size` summed over the slot's members (`0x10759F00`). S and B tie at 2000, so their order falls out
  of the partitioning of the whole table: with one 16-ref `stage_idx` slot B comes first, with three smaller slots S
  does. A model of the sort (scratch `h3w/qs.py`, `run(slots)` with `(name, size, refs)` in creation order)
  reproduces the base, the duplicated-tail variant and the fold of `game_mode_2`. Worker H2 mapped both frames
  (10.5 and 9.6f) and showed that 9.6f's slot sharing follows lifetimes, so it hints at the variable set but does
  not prove identity; worker H4 (permuter, 4361 compiles) found nothing below 8 in a 1-byte slot.
## Frontend::SetupMenuStringsOptionsElements_4B0220 (Oct 19): matched (84 -> 0)

The store chaining was the whole problem, and the rule behind it is now in `docs/matching_quirks.md` ("The
scheduler tells field stores apart per base pointer").
- Bisecting a stand-alone copy of the function: the first statements alone give unchained stores; adding the
  page 1 option 1 `field_80_menu_page_target = 260` store (the 33rd distinct location through `this`) adds one
  edge, `0x134 -> 0x13A`. A logging C2 (`Scripts/x87_sched/alias_log.py`) shows why: the alias test compares
  per-base location entries, `0x134` and `0x13A` both had bit 31. In the whole function `this` has 96 tracked
  locations (the per-base cap), all but the last 31 of them share bit 31 and the rest are untracked, so every
  store is chained.
- Top block in `sched.sh`, base source: `mov ebx,1` 126, `0x134` store 124, `mov edi,300` 124, `0x13A` 122,
  `mov ebp,3` 122, `0x13C` 120, `0x136` 118, `0x13E` 116 (a chain, 2 apart). With page 0 written through a
  pointer: the three defs 106, the `0x134` store 104 (`this` base, aliases the page stores through the
  points-to sets), the four page stores 102 each, in IL order: the original's top block once
  `number_of_options = 3` is the first page statement. 84 -> 20 with every page through its own pointer
  value.
- The task's candidates: a reference to the page, a pointer local, and one `MenuPage* pPage` reassigned
  per page all give the same code (each value gets its own base). `field_136_menu_pages_array->` for page 0 keeps
  `this` as the base (no change). The struct types (unions, byte arrays) play no part.
- 20 -> 0 by statement order only, now that equal priorities keep the IL order: page 6 `elements[2]` font store
  (the `field_120` load) before `options[0]` type, page 5 `elements[1]` font right after its ypos (each 20 -> 16),
  and page 1 elements 4 to 9 in the natural type, x, y, shape order (12 -> 0; the scattered order came from
  fitting the chained schedule).

Kept form: one `MenuPage* pPage;` set to `&field_136_menu_pages_array[k]` at the start of each page.
Full build in the worktree: `[3413/3413] funcs OK`.

## CarAI::UpdateStateMachine_44E560 (Oct 20): matched (186 -> 0)

Cluster D (the last difference, see the Oct 14 section) was a source fact, found through the 1999 builds.
- The other retail builds: 9.6, 10.1 (Russian) and 10.5 Japan (Dec 1999) have the same USM once addresses are
  masked, the 8.9 demo differs by one error-log call. Their follow_behind keeps a flag in `%bl`: set to 1 after
  the settle test, cleared on the failure paths, `test %bl,%bl; jne <epilogue>` after the block. The same `%bl`
  holds `bOvertake` elsewhere in the function. 9.6f (VC7) also has no helper call there, so the flag is a local.
- In our 10.5 the flag is gone (SP4 threads it into direct returns), but writing it in the source is what gives
  the `test %eax,%eax` and the block-local `xor %eax,%eax`: the jump to the flag test after the stores changes
  the block graph, so the compare block and the owner stores fall in different register-allocation regions.
- Kept form: `bOvertake` reused as the hand-off flag (`= 0` at the start of the case, `= 1` after the pChase
  stores in both branches instead of `return`, `if (bOvertake) return;` after the settle block). The pChase
  stores are written in the 1999/9.6f order (state, settle, side), same bytes as the other order under SP4.
- A new `bool` local for the flag gives the right D site but scores 384: the extra local shifts registers at
  the first `PolarToCartesian_41FC20` and before the steer probe. Reusing `bOvertake` gives 0.
- Inline budget: the flag costs 21 front-end nodes, and the inline decisions only stay the same for a caller
  size of 7853 to 7866. 5 compiled-out asserts (2 nodes each, no code, no entry) are dropped to compensate:
  the follow_behind `TargetCar` one, its three `pPhysics` ones, and the one at the start of move_left_3. Which
  asserts go does not change the bytes.
- The two cluster C spellings are still needed with the flag (each plain form costs 4).

What the 1999 builds are worth as oracles (details in `docs/matching_quirks.md`, "Other retail builds"):
- 10.5 Japan is not our source compiled by an older C2. Its objects have no `@comp.id` (VC5-era compiler).
  Over 687 matched functions of 9 TUs, SP4 output equals Japan for 424 and RTM (`msvc6.0`, same as `msvc6.3`)
  for 411. Where RTM and SP4 differ (71), Japan agrees with SP4 13 times and with RTM never.
  Over the whole exe, 1448 of 2357 paired matched functions are identical to Japan.
- The RTM/SP4 difference in USM comes from C1XX, not C2. The RTM and SP3 C2 have the same 0x400
  optimizer-entry cap. Japan's USM stays under the cap (its prologue equals our compile with the cap raised),
  so it cannot confirm the 35 extra entries.
- The 1999 alongside twins have a 5-entry `task_type` jump table: a non-empty dead `case 1` was removed by
  10.5. Empty `case 1: case 2:` labels make no table. The left/right asymmetries (the extra `bOvertake = 0`,
  `bOvertake` on the stack on the left and in `%bl` on the right) are the same in 1999 and 2001.

Full build in the worktree: `[3415/3415] funcs OK`.
## UpdateStateMachine_44E560 (Oct 19 evening): five theories

Still 186 with the stock compiler (`Scripts/usm_44e560/experiment.patch`), 0 with `c2pred P659`. All three
patch items are still needed: the 35 entries of header padding, the two cluster-C spellings, and the D compare.
- **Const-0 web composition (cluster D): refuted.** Predicate 0x107129B0 (op 0x2f) only looks at the compare's
  operands: the 0 stays an immediate only for a kind-1 IL temp whose record has +4 != 2. Otherwise the const-0
  record is looked up in the hash at 0x1079D750 (created at 0x10712BFE if missing). The web's extent never
  decides. One const-0 record covers the whole function (101 uses). A region-walk log (patches at 0x10742B3A and
  0x10742A4C) puts blocks 658, 661 and 663 in one region on all three passes, and region sets are unions.
  - Static linkage, one at a time, of the 57 CarAI globals and of the externs `gCarChaseTaskTable`, `gPolice`
    and `gSpriteGrid`: 186 at best. ypos 222, zpos 495, TargetX 529, all together 577.
  - About 25 forms of the call value (const pointer, declaration in the condition, ternary, casts, `NULL`,
    references, two variables): 186, 430 or 3283.
  - Literal spellings (`0u`, `(u16)0`, `false`, chained store): 186.
  - The site keeps `xor %edx,%edx; cmp %edx,%eax` in all of them, and on every cap from -35 to 130.
- **The 35 entries.** `Scripts/usm_44e560/entry_probe.py` (branch `claude/usm-t2`) measures a construct's
  entries and nodes on a probe TU in about 5 s.
  - Only a declared, never-read local gives 1 entry with 0 nodes (also with `register`, an array or a POD struct).
  - A local plus a compiled-out assert costs 1 entry and 2 nodes, a distinct string literal 1 entry and 4 nodes.
    `static`, `extern`, `typedef`, `enum`, labels and `sizeof` give 0 entries.
  - Only the total counts. Unused locals in `PolarToCartesian_41FC20` (29 expansions), `Fix16::operator>` (5)
    and `GetOppositeFace_42A660` (1) also give 186 / 0.
  - Neither 9.6f nor the out-of-line 10.5 copies can show such a local, since VC6 and VC7 both drop dead locals.
- **VC7 witness against 9.6f 0x42D820.**
  - In both pOwner branches of follow_behind, 9.6f stores `field_C_chase_state = choose_side_5` first. VC7 keeps
    the source order there, so this is likely the original order (branch `claude/usm-t3`, 9a889481).
    - With it: P659 still gives 0, but stock gives 240, because the const-0 web then also takes the no-owner
      branch's `movw $0`.
    - So the real fix for D must also leave that store as an immediate.
  - pOwner was already a real variable in 9.6f (VC7 `cmp %ebp,%eax`).
  - `heading_delta` goes through `Ang16::operator>` in 9.6f (VC7 diff 468 -> 332 lines), but that breaks the
    VC6 inline budget (3237).
- **Cluster C** costs exactly 4 (without the two spellings: 190, and 4 with P659).
  - The original has two more CSE numbers before `IsAngleAhead_405C60(&field_10_angle, ...)`.
  - A spelling adds one only when it makes the alongside left/right twins asymmetric (which side does not
    matter). Symmetric spellings cancel out.
  - Only other form at 186 / 0: `field_654_max_wanted_level - 1 ? 10 : 50` with `3u <`, still one-sided.
  - The Oct 19 rules do not apply here. In-TU definitions and statics have no effect or are rejected. The
    scheduler alias rule and the slot quicksort cannot matter: P659 already gives 0, so schedule and slots agree.
- **Integration**: 135 candidates through a 2 s stock + oracle harness. The cost of D is additive and
  independent of every other change, and no candidate turns it into `test`. With D and the else store both
  pointing there, a different block graph through the region walk is the remaining route.

**Round 2 on cluster D (Oct 19 night, five workers): the region-walk requirement is now exact, and no source form meets it.**
- D2 read the walk (0x107429ee): 3 passes over the uncoloured ranges of the pass (363 blocks at colour time), blocks
  visited in block-list order, a block joins the region of the first predecessor (then successor) whose region
  leaves it a free register (free = 0x1de minus the registers taken in the block; a region accumulates the union of
  its blocks' taken registers). In the compare / side-test / owner-stores chain one region covers everything with
  union 0x19e: ebp is the only common free register and makes every join. A forced boundary anywhere in that chain
  in pass 1 or 3 gives 0 (in pass 2 it breaks the result). The "ebp taken" route is closed (the only ebp here is a
  codegen temp and the target has the same code), leaving two mechanisms: a predecessor in region 0 (no uncoloured
  range live there, or all 7 registers taken), or the block-list order (a block visited before its predecessor has a
  region). Tool: `$S/usm7/d2/mkforce.py` (region logger + forcer).
- D3 read the constant record: one record per value per function (the hash key is kind + low 32 bits, never size or
  type; enums, `(u16)0`, `x -= x`, `sizeof` forms fold before the pass), the predicate keeps an immediate only for a
  kind-1 temp; a store of 0 to memory always joins. With the oracle the owner block's two zeros become their own
  coloured piece (block-local `xor %eax`) and the else's zero an immediate: the compare's use is what links the two
  sibling blocks. So nothing on the source side can give the owner block a separate 0.
- D4 (9.6f under VC7): the original site is T3's state-first form with two `return`s (9.6f's single tail is a VC7
  cross-jump: the 5 kept in ebx needs three uses); the inverted form is excluded by the caller size; the physics
  helpers as calls make the whole case identical to 9.6f under VC7 but break the VC6 inline budget (as noted on Oct
  14). Stock 240 / oracle 0 for that form.
- D1 (426 variants of the site: store orders, else first, merged conditions, inverted inner test, nested forms,
  ternary condition): every form that keeps the target's two-tail layout reduces to the same block graph (C2 threads
  the second pOwner test, the front end canonicalises empty and inverted ifs), the regions never move, and the
  compare stays `xor; cmp`. Only the then-branch's store order decides whether the else's zero joins the web.
- D5: the final form without D is on branch `claude/usm2-d5` (not merged): 34 entries from an `s32 unused;` in
  `Ang16::PolarToCartesian_41FC20` (29 expansions) and `CarPhysics::TurnClockwise_42ABA0` (5), the smallest
  impact (only this function changes across the 9 TUs that use them; a `#pragma warning` around a body written
  inside the class is ignored, VC6 compiles those bodies after the `};`, so the helpers are defined after their
  class), the two cluster-C spellings commented in Source; 186 stock / 0 oracle. Untested: the block-list order
  as a boundary cause (D2's route (a)), interleaving owner and pChase stores, a region-0 predecessor.

**Round 3 on cluster D (Oct 19 night, three workers): all three remaining routes are closed.**
- R1 (a predecessor left in region 0): the five uncoloured ranges of pass 1 are not variables but constant records
  (the int 0 and the bytes 1, 2, 3, 4 of the `mov $n,%bl` stores at the function start); in pass 3 they are the 10,
  a piece of the 0 and the byte 3. A constant is live from use to use, and the 0, the byte 1 and the byte 3 are live
  in every block of the chain (the 0 stays live in the CheckSprite block even when the compare no longer uses it,
  because of the owner, pChase and else stores of 0). No source change can end all of them before the chain:
  `> (u16)10`, `>= 10`, `(u16)0`/`(s16)0` stores, `pOwner` declared earlier keep the walk identical; loading
  `field_30_pTargetPed` or `gCarChaseTaskTable_678E30` into a local first only adds taken registers (410..436).
- R2 (block-list order): at colour time `[func+8]` is exactly the final layout. 29 forms (`do { } while (0)`, `if (1)`,
  `for (;;) { break; }`, labels, `switch` on the inner test, `goto`, owner or else block placed before the call)
  either keep the visit order 656, 660, 663, 665 (186) or change the layout too (else first 244, switch on
  `pOwner != 0` 256). In the target layout each chain block follows its only predecessor, so no layout-preserving
  form visits one first. New with mkforce: a boundary at the compare block or at the owner stores gives 0, but one
  at the four CheckSprite blocks (or higher, at 649 or 621) gives 186, because block 687 (the side test's fall
  through) joins its first placed predecessor, the CheckSprite block, and the union grows back.
- R3 (a constant coloured ebp then dropped): with a combined ralog + region-walk C2, the walks run after rounds 1,
  3 and 6; no range takes ebp in rounds 1 and 2, and the three later ebp variables are not live in the chain. The
  only constant given a range in the whole function is the 0 (edi round 5, then edx round 8, the `xor edx` of the
  site); 5, 10, 100 and 3 never get one from stores, only from pushes. An extra `push 100` gives a constant coloured
  ebp in round 6, which takes all 7 registers in the compare block in pass 3 (region 0, the wanted boundary, site
  becomes `test`), but ebp is already saved for variables here so the constant is kept (`mov $0x64,%ebp`), and the
  original loads no immediate into ebp, ebx or esi. Tools: `$S/usm7/r1/mkv.py` (`@V` per range with the constant
  value, liveness in `@B`), `$S/usm7/r3/mkforce_ra.py` (colour decisions and walk in one log).

## `DMA_Video_LoadDll_5EB970` (Oct 19): 1360, a different C2 for the library

Score 1360 with the current scorer (`WIP_IMPLEMENTED` stripped), source unchanged. The instructions are all
right; only which `return -1` tails are kept differs, and the reason is the compiler, not the source.

- **Per site** (both exes): sprintf `lea` / MessageBoxA `lea` follow the round robin, site k in class
  (k-1) mod 3: eax/ecx (sites 1, 4, ..., 22), ecx/edx (2, 5, ..., 20), edx/eax (3, 6, ..., 21). Ours picks the
  same registers at every site. The original keeps the tails of sites 20, 21, 22 (plus the LoadLibrary
  failure), and every other site jumps to its class's tail at `push <buffer reg>` (n=6). Ours: class eax/ecx
  jumps to site 22, class edx/eax to site 3 except 21, class ecx/edx keeps all 7 tails (11 in total).
- **cjlog** (`@C` lines, now in `patch_c2.py`): exit list [22, 21, ..., 1]. 21 and 20 against P0 = 22 match only
  `call FreeLibrary` (sum 11, totals 0: rejected). 19 matches n=6 (sum 22: merged, P0's total 22). From then on
  every cross-class site matches `call FreeLibrary` alone with sum 11 + total 22 > 20 and merges, which breaks the
  class structure. The tails at the `call` label are then merged by later sweeps into the 11-tail result.
- `--rank` forcing the order [22, 21, 20, class of 20, class of 21, class of 22] gives 0, and so does the plain
  source with `--noacc` (the totals term removed). No source order can give that grouping (it follows register
  classes), and every source form tried keeps the order: `do { } while (0)`, a local handle (1600), the same code
  compiled as C (`/TC`, standalone copy: also 11 tails).
- `--noacc` on every TU changes 19 MATCH functions (for example `CarAI_78::ManageTrafficCarDirection_448CE0`,
  `Ped::AttackTargetStateMachine_46D460`), so the game's C2 has the term. The 9.6f copy
  (`Load_DMAVideo_DLL_4D2E50`) is byte-identical to 10.5 although 9.6f was built with VC7, so the function comes
  from a prebuilt DMA library, built with a C2 whose cost check lacks the totals (another VC5/VC6 build).
- What would match: compiling `dma_video.cpp` with a C2 patched like `--noacc` (or the library's real compiler).
  Not done, since it means a second toolchain for one TU; `DMA_Video_Unload_5EB8C0` and the stub match either way.
- Which compiler: the Rich header of 10.5.exe lists one C++ object and three C objects from build 8830 (product
  ids 0x1D/0x1C, a VC7 pre-release), and 9.6f.exe has the same single 0x1D/8830 object next to its 9466 ones. Our
  VC7 13.00.9466 (`Scripts/compile_vc7.sh` flags, then `/O2`, `/O1`, `/Ox`, `/Os /Oy`, `/O2 /Oy-`) scores 1608,
  1160, 462, 1412, 575: `/Ox` keeps the 10.5 register picks but lays the error blocks after the function body.
  The library was built with that 8830 compiler, which the project does not have.

### Oct 22: the level editor's `dllload.lib`, and the conclusion

- The GTA2 level editor ships `dllload.lib`: one object, `Debug/dllload.obj` (Apr 13 1999), the loader of the editor's
  3DMA, Polygon and Cache DLLs. It uses the same `load_gbh_func` macro and the same strings ("Can't Find Function
  Called %s", "Error Patching DLL Function"), but it is a debug build (`__chkstk`, ebp frames), so it gives no
  target code. Its `S_COMPILE` record says C (not C++), Pentium, compiler 11.00 (VC5).
- So DMA compiled this loader outside the games' builds, with whatever compiler the tool used: VC5 for the editor,
  the 8830 C++ compiler of the Rich header for 10.5 and 9.6f.
- Every compiler we have gives the same code for a standalone copy, as C and as C++, `/O2 /G5`: VC6 RTM, SP3, SP4,
  SP5, SP6 and VC7 13.00.9466. A `goto fail` to one shared failure block is not the source either: VC6 then moves
  the `sprintf` into the shared tail too, where the original keeps one per site.

Conclusion: the source is right and the function stays `WIP_FUNC`. Matching it needs the 8830 compiler (or a
`--noacc` C2) for this one function, built apart like DMA's library; it says nothing new about the game.
