# Daddy, Catch!

A silly third-person game set in a chunky, candy-coloured toy kitchen. You play a little kid. The parent in the kitchen is busy cooking, cleaning and carrying things, and you are not making their day easier.

- **Dad mode** is a throwing game: pick things up off the floor and throw them at Dad while yelling "Daddy, catch!"
- **Mom mode** is a sneaking game: creep up behind Mom, prank her, and outrun her when she chases you.

Push either parent too far and they turn into a monster, and the game becomes a dodge-and-escape race to your bedroom door.

## Running it

The whole game is one file, `index.html`, with no build step and no dependencies. Open it in a browser:

```bash
open index.html
```

Or serve the folder and visit http://localhost:8000:

```bash
python3 -m http.server 8000
```

The fonts (Lilita One and Fredoka) come from Google Fonts. Offline, the game still runs with fallback fonts.

## Controls

| Action | Keyboard | Mouse or touch |
|---|---|---|
| Walk | Arrow keys | Click or tap the floor |
| Pick up a toy (Dad mode) | Walk over it | Click the toy |
| Aim (Dad mode) | Aims at Dad by default | Move the mouse |
| Throw (Dad mode) | Hold Enter to wind up, release to throw | Hold the button, release to throw |
| Shout "Daddy!" (Dad mode) | Space | "Shout" button |
| Prank Mom (Mom mode) | Space | Click Mom, or the "Prank Mom!" button |

Pick **Dad** or **Mom** under "Who's in the kitchen?" on the start or end screen. The game remembers your choice.

A round lasts **90 seconds**. Sound effects and spoken lines can be switched off with the **Sound** button.

## Dad mode

Dad moves between chores: stirring soup at the stove, washing dishes at the sink, sweeping, and carrying a heavy box. Walk over a toy to pick it up, aim at Dad and throw.

**Reading Dad.** How fast Dad reacts depends on what he's doing. At the stove or sink he has his back to you and is slow to turn around. Shouting "Daddy!" first makes him look your way, but shouting too often annoys him.

**Lob or fastball.** The longer you wind up, the faster the throw and the more your aim wobbles. Distance matters too:
- A soft lob from the back of the room gives Dad time to turn and catch it.
- A fastball from up close gets there first and hits him.

**What you can throw:** bricks, Lego bricks, squishies, jackets, backpacks and the occasional stick of dynamite. Dynamite explodes on impact and leaves a soot mark on Dad's shirt.

**Scoring**

| Event | Giggles | Dad's patience |
|---|---|---|
| Dad catches it | +100, plus 25 per catch in a row | +6 |
| Head bonk | +80 | −36 |
| Chest hit | +40 | −12 |
| Shin hit | +25 | −8 |
| Dynamite explodes on him (extra) | +50 | −8 |
| He drops the box to catch | +150 | −8 |
| Shouting "Daddy!" again too soon | | −4 |

## Mom mode

Mom does the same chores, but carries a laundry basket instead of a box. You don't throw anything here: you prank her.

1. **Sneak up** behind Mom while she's busy at the stove or sink. A "PRANK!" label appears over the kid when you're close enough.
2. **Prank her** with a BOO!, a plastic spider or a whoopee cushion.
3. **Run.** Mom jumps out of her skin, then chases you for a few seconds. She's slightly slower than you. If she catches you, you lose a heart. Three catches and you're **Grounded!**

| Prank | Giggles | Mom's patience |
|---|---|---|
| Sneak prank (her back is turned) | +120 | −25 |
| Prank she sees coming | +40 | −10 |

## Monster mode: escape to your room

When the parent's patience reaches zero, they turn into a monster: red skin, black eyes, horns and an evil grin. You have **three hearts**.

- **Monster Dad** throws everything back at you. A red circle on the floor shows where each thing will land.
- **Monster Mom** cracks a giant licorice whip. A red stripe on the floor shows where it will crack.

Step out of the red area before the hit lands. They attack faster as time goes on. After about 10 seconds your **bedroom door** opens on the far side of the room. Reach it to escape (+300 giggles). Get hit three times and you're sent to your room.

The 90-second round timer pauses while you're escaping.

## Your little sister

Your little sister toddles around the kitchen in a pink dress and pigtails.

- **With Dad,** she steals toys off the floor and lobs them at him with a tiny "Daddy, catch!". Her throws don't count toward your score.
- **With Mom,** she's a tattletale. If you're sneaking nearby, she runs over shouting "Mommy! He's sneaking!", and Mom turns around to look.
- **When a parent turns into a monster,** she covers her eyes and hides. Monsters never aim at her.

## How it's built

- Everything is drawn on one `<canvas>` with a simple perspective projection. The characters, kitchen and props are built from shaded boxes with dark outlines.
- Thrown items follow an exact arc to the point you aimed at, so they land where you aim whatever the frame rate.
- Sounds are made with the Web Audio API, and the spoken lines use the browser's speech synthesis where it's available.
- Your best score and your Mom or Dad choice are saved in `localStorage`.
