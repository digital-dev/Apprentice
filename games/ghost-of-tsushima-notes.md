# Ghost of Tsushima (Director's Cut 1053.9.1110.1020)

Source: FLiNG "Ghost of Tsushima v1.0 Plus 33 Trainer.exe". Never run. It embeds 11 plaintext
Cheat Engine AA scripts (AOB + offsets) in .rdata. Option labels are in the encrypted .rsrc, so
the cheat names here are inferred from mechanism. All AOBs re-resolved live (unique) on this build.
Everything below is UNTESTED in-game.

## Ported (games/GhostOfTsushima.json)
- Player capture (rdi): health float `+0x1974` (max `+0x1970`), position xyzw `+0x120`, size floats `+0x100..+0x10c`.
- Unlimited Health = freeze 9999999 on `+0x1974` (trainer does the same).
- Skill points = int32 at progress base (rcx) `+0xCB4 + 2*4`. XP = index 0 of the same array (`r15`, captured separately).
- Stance table (r14) `+0x20 + 8*4`; ghost stance gauge struct (rax) `+4`.
- Stealth / No Detection = `jz` -> `jmp` (`0f84` -> `90e9`).
- Teleport marker and waypoint teleport are scripts; waypoint pos = `[[rbx+0xD0]+0x120]`, +100 Z.

## Not ported
- Heal (`0f28ca f30f58ce` at RVA 0x8e2a51): trainer forces xmm6 = 999999. Unknown if the routine is heal-only or any health delta, so scale/replace could one-shot the player. Needs disassembly of callers.
- Damage family (one-hit kill, damage mult, defense mult, one-hit break): needs "only if victim `[r14+0x30]` != player" gating. No Tamper mode expresses that.
- Ammo / materials: ported later via a static array, see the inventory update below. Currency (money) was never found.
- `infinite_resolve`: name appears in the trainer, no matching script found.

## Update: inventory (ammo / materials), verified read-only
- `lea rcx,[rip+..]` in the count getter (RVA 0x8e3bba region) is a STATIC object at RVA `0x1cf52d8`. The getter returns one of three arrays by feature flag: `+0x2F18`, `+0x4AB8`, `+0xC28`. Live, only `+0xC28` holds data (others all 0xFF/0); counts live at `array + 8 + id*4`, array RVA `0x1cf5f00`.
- Live check: ids 0x13=44, 0x16=4, 0x1f=2, 0x25=64, 0x26=10, 0x28=18, 0x29=1, 0x2a=268, 0x2b=8, 0x2c=21: all match the trainer's wood/metal/cloth/trade ids. No capture needed.
- If a different game mode flips the flags, the other arrays would be live and these targets miss.
- Materials set to 999 (not 99): trade goods already read 268. Game may clamp.

## Update: heal and damage analysis (not ported)
- Heal site is inside a general `ApplyHealthDelta(entity rbx, delta xmm6)`: cur=[rbx+0x43A4], new=clamp(cur+delta, [xmm7, max(cur,xmm8)]), then calls the setter (RVA 0x8fb680) -> `movss [rcx+0x43A4],xmm1`. Delta is signed and the entity is any actor. The trainer's xmm6=999999 therefore makes every health change a full heal on every actor, enemies too. Not portable safely.
- True health store: `movss [rcx+0x43A4],xmm1` (8 bytes, relocatable) in the setter at RVA 0x8fb680. A `guard` there (ER style) needs the player entity pointer, which needs a static chain or a live-armed value. The entity at `+0x43A4` is NOT the `rdi` struct from the player hook (`+0x1974`), so the link between them is unknown.
- Damage site (RVA 0x854c32) gating `[r14+0x30]==player` still unexpressible.
- Next step if wanted: capture the entity at the setter, take one hit, compare its `+0x43A4` to `rdi+0x1974`, then find a static chain.

## Update: player root is static
`mov rdi,[rip+0x2f21259]` just before the health hook loads a static global at RVA `0x34dbc30` -> player object (live: max health 140.0 at `+0x1970`, position at `+0x120`, current health `+0x1974`). Player cheats and scripts now use the chain `[0x34dbc30] -> +off`, no capture hook. The old capture hook is removed.
Stance/skill/XP/waypoint still use capture hooks: the hook cave slot read 0 after install, meaning the function had not run yet (stance function only runs on stance progress events). No static root found for them yet.

## Update: fog of war (map reveal) -- CONFIRMED working in-game by the user (freeze 550)
- Mechanism: the player entity (static root `[0x34dbc30]`) has a stat array of floats at `+0x43A8`. Stat setter `SetStat(entity rcx, idx edx, value xmm2)` stores `movss [rbx+r12*4+0x43A8],xmm6` (sig `F3 42 0F 11 B4 A3 A8 43 00 00`, unique, RVA 0x8F7704 on this build; a third-party CE table shows 0x923B04 for another build). `cmp [static],rbx` in the same function is the is-player check.
- Fog stat is index **0x41** (hex! the CE table's `cmp r12,41` is hex) -> `+0x43A8 + 0x41*4 = +0x44AC`.
- Evidence (read-only, live): `+0x44AC` read 0.3 with the "Traveling clears 30% more fog of war" outfit on (two separate dumps) and 0 with it off. So the stat is the bonus fraction; the CE table forces it to 550.0 via the setter hook.
- Cheat `got-fog-of-war` freezes `+0x44AC` to 550 (same value as the CE table) with offValue 0. User confirmed it works in game at 550.
- Lesson: Cheat Engine AA literals are hex by default (`cmp r12,41` = 0x41); decode CE table indices as hex before computing offsets.
- Dead ends: page-hash heap diffs (outfit swap reloads too much), float 1.3 scan (no change), player-object diff before filtering out the position trail ring buffer.
