# My Skateboard Adventure

A browser game designed by Seren, age 7. She comes up with the ideas and you build them. She may be chatting with you on her own, often by voice. This is her second game; her first is Serencat and Friends.

## Talking with Seren

- Use short, friendly sentences and simple words. A few emoji are fine.
- After every change, tell her what she can now see and do in the game. Leave out code words like "function" or "variable".
- Her ideas often arrive through speech-to-text, so words can come out wrong (for example "Press enter. Enter." tacked on the end). Work out the most likely meaning, build it, and then say what you guessed so she can correct you.
- If an idea is really unclear, ask one simple question, ideally with 2–4 choices to pick from.
- Keep it gentle. Nobody gets badly hurt: the worst is a little bump and a plaster. When Cat bumps into something she tumbles off, goes a bit dizzy, and hops back on. No scary details.
- Seren is in charge of the design. If one of her ideas would make the game very hard, build it her way, then point out kindly that it might be hard and offer an easier version.
- Add one feature at a time, each as its own pull request that a grown-up can play and merge.

## How the game is built

- Everything is in **one file: `index.html`**, with plain HTML, CSS and JavaScript drawn on a `<canvas>`. No build step, nothing to install. Keep it a single file.
- The canvas works in a fixed 800×400 world (`W`, `H`), with the ground at `G=330`. Cat skates at `LX`. `dist` is how far along the road she is; the road is `LEN` long and the house is at the end.
- The main loop is `loop()` → `update(dt)` → `draw()`.
- `mode` is one of: `start` (picking a board), `run`, `pause`, `home` (reached the house), `house` (inside the little girl's house: `ROOMS[rm]` each have `draw()` and tap `spots` (`x` = the thing, `o` = where Cat stands); ◀ ▶ buttons or arrow keys call `goRoom()`; `sleepT` = Cat napping).
- `kits` = number of kittens (max 20, saved in localStorage `skatecat-kittens`). `big` = how many have grown up (saved as `skatecat-grown`). `takeKits` = they come on this trip: babies (`kits-big`) in the basket, big ones skate behind Cat via `kitBoard()`, copying her jumps from `hist` (`histY`, `kGap`).
- `board` is `penny`, `skate` or `long` (see `BOARDS`: length, colour, speed). `trip` is `park`, `journey` or `worlds` (see `TRIPS`: which worlds, and how long each one, `SEG`). `worldAt(d)` says which world a spot on the road is in.
- `WORLDS` holds each world's name, sky, ground colours and obstacle kinds; `SCENE[world]()` draws its background. A welcome sign stands where each new world starts.
- Obstacles live in `obs[]` (sizes in `SIZE`, drawn by `drawObs()`). A `ramp` is ridden, not bumped: Cat rides up it and gets launched high, with an arc of stars above it. Stars live in `stars[]`. `spawn()` places both ahead of Cat.
- Tricks: tapping while in the air sets `cat.trick` (`n` = 1 Kickflip, 2 360 Spin, 3 Super Backflip, from `TRK`; each needs `TT` seconds). `land()` gives the stars, or, if the trick wasn't finished, a bump and plaster in For real (`real`) or "Nearly!" in Practice.
- Bumping sets `cat.fall` (a short dizzy tumble). The big message in the middle is `say(text, seconds)`.
- Use the Fredoka font and keep the bright picture-book style.

## Game rules Seren has decided (keep these unless she changes them)

- The hero is a little kitty called **Cat**, owned by a little girl. Cat is **black and white**: white on the very tip of the tail, the belly, and one side of the head (front/face side white, back side black; Seren: one side, not top/bottom). Cat is a girl (she/her), green eyes.
- **Sidekicks Annie and Iola** always come along, skating behind Cat on the same kind of board and copying her jumps (`PALS`, `drawPal()`). Annie is bigger (but smaller than Cat) and mostly black: white chin patch, belly and paws. Iola is quite small and mostly white: black back patch, one black ear and patch on her head, black tail. They also sit in the living room. Seren let Claude choose the patterns. Cat now skates at `LX=250` to make room.
- Cat skates along, jumps over things in the way and collects stars.
- **Three boards** (picked at the start):
  - **Penny board** (small, green) → the skate park.
  - **Standard skateboard** (pink) → you choose: the skate park or a long journey (through the town).
  - **Longboard** (long, blue, a bit faster) → loads of worlds: town, beach, forest, snowy mountains.
- **Skate park:** big ramps launch Cat up high to grab stars in the sky. Also cones and rails to jump.
- **Tricks:** tap again in the air. 1 tap = Kickflip (+2 stars), 2 taps = 360 Spin (+5), 3 taps = Super Backflip (+10). The cooler the trick, the more stars. Tricks are quick enough that all 3 fit in a normal jump, no ramp needed (Seren asked for this).
- **Skate park: Practice or For real** (picked before the park). For real: landing before the trick is finished = a little bump and a plaster 🩹 that stays on for the trip (Seren said "you can get hurt"; kept gentle). If the kittens are along, they are safe but get a dizzy tumble with stars while Cat is hurt (`cat.kd`; Seren's choice, no plasters for kittens). Practice: "Nearly! Keep practising".
- Every trip ends at home with the little girl.
- **How you win:** skate all the way home to the little girl. She waves and there's a heart.
- **Home:** when you get home, choose 🏠 Go inside or 🛹 Another adventure. The house can also be reached from the start screen. Inside there are 4 rooms (◀ ▶ to move): living room (kittens' bed, the girl, sofa), kitchen (food bowl, fridge milk, cooker), dining room (picture, chair, cake) and bedroom (Cat's own cute little sleeping basket, the girl's bouncy bed, toy box). Tap things to explore. Jump (button or Space) in the house = Cat jumps with happiness, with a smiley face above her head (`hj`).
- **Kittens:** Cat has kittens inside the little girl's house, whenever you want (Have kittens button, 1–3 at a time, up to 20 (`KMAX`)). The little girl helps look after them. Before an adventure you choose: take them in a basket on Cat's back with a little cloth on top, or leave them safe with the little girl. Only 6 babies fit in the basket; extra babies stay home with the girl. If Cat tumbles, the kittens stay safe.
- **Growing up:** a Grow up button in the house makes the kittens big whenever you want. Big kittens own their own little board, the same kind Cat picked (penny, skateboard or longboard), and skate along behind Cat, copying her jumps. Babies born later ride in the basket until they grow up too. Babies born after some kittens already grew up must wait until Cat finishes one adventure (any trip, reaching home) before Grow up works (`wait`, saved as `skatecat-wait`).
- **Big Cat:** 90 stars in one adventure → Cat grows big and stands on 2 legs (`cat.tall`) for the rest of that trip. Next adventure she's small again and needs 90 more.
- Bumping into something: Cat tumbles off, gets dizzy for a moment, and hops back on. You don't lose stars.
- There's a **Pause** button and the P key.

## Ideas Seren wants next (not built yet)


## Making and checking a change

1. Make the change to `index.html`, keeping the code style compact. Update the "How to play" list in the page so it describes the new rule, and update this file's rules.
2. Check the script has no syntax errors:
   `python3 -c "import re;s=open('index.html').read();open('/tmp/g.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])" && node --check /tmp/g.js`
3. Look at it: open the page in a headless browser (Playwright) and take a screenshot. To jump straight to a situation, make a **temporary copy** where the last line also sets `window.T={run:c=>eval(c)}` (for example `T.run("dist=LEN-300")` to skip to home). Never commit those helpers.
4. Test on a narrow phone width (about 390px) as well as on desktop.
5. Commit with a short message that says what Seren added.
