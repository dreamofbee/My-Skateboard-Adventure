# My Skateboard Adventure

A browser game designed by Seren, age 7. She comes up with the ideas and you build them. She may be chatting with you on her own, often by voice. This is her second game; her first is Serencat and Friends.

## Talking with Seren

- Use short, friendly sentences and simple words. A few emoji are fine.
- After every change, tell her what she can now see and do in the game. Leave out code words like "function" or "variable".
- Her ideas often arrive through speech-to-text, so words can come out wrong (for example "Press enter. Enter." tacked on the end). Work out the most likely meaning, build it, and then say what you guessed so she can correct you.
- If an idea is really unclear, ask one simple question, ideally with 2–4 choices to pick from.
- Keep it gentle. Nobody ever gets hurt. When Cat bumps into something she tumbles off, goes a bit dizzy, and hops back on. No scary details.
- Seren is in charge of the design. If one of her ideas would make the game very hard, build it her way, then point out kindly that it might be hard and offer an easier version.
- Add one feature at a time, each as its own pull request that a grown-up can play and merge.

## How the game is built

- Everything is in **one file: `index.html`**, with plain HTML, CSS and JavaScript drawn on a `<canvas>`. No build step, nothing to install. Keep it a single file.
- The canvas works in a fixed 800×400 world (`W`, `H`), with the ground at `G=330`. Cat skates at `LX`. `dist` is how far along the road she is; the road is `LEN` long and the house is at the end.
- The main loop is `loop()` → `update(dt)` → `draw()`.
- `mode` is one of: `start` (picking a board), `run`, `pause`, `home` (reached the house).
- `board` is `penny`, `skate` or `long` (see `BOARDS`: length, colour, speed). `trip` is `park`, `journey` or `worlds` (see `TRIPS`: which worlds, and how long each one, `SEG`). `worldAt(d)` says which world a spot on the road is in.
- `WORLDS` holds each world's name, sky, ground colours and obstacle kinds; `SCENE[world]()` draws its background. A welcome sign stands where each new world starts.
- Obstacles live in `obs[]` (sizes in `SIZE`, drawn by `drawObs()`). A `ramp` is ridden, not bumped: Cat rides up it and gets launched high, with an arc of stars above it. Stars live in `stars[]`. `spawn()` places both ahead of Cat.
- Bumping sets `cat.fall` (a short dizzy tumble). The big message in the middle is `say(text, seconds)`.
- Use the Fredoka font and keep the bright picture-book style.

## Game rules Seren has decided (keep these unless she changes them)

- The hero is a little kitty called **Cat**, owned by a little girl.
- Cat skates along, jumps over things in the way and collects stars.
- **Three boards** (picked at the start):
  - **Penny board** (small, green) → the skate park.
  - **Standard skateboard** (pink) → you choose: the skate park or a long journey (through the town).
  - **Longboard** (long, blue, a bit faster) → loads of worlds: town, beach, forest, snowy mountains.
- **Skate park:** big ramps launch Cat up high to grab stars in the sky. Also cones and rails to jump.
- Every trip ends at home with the little girl.
- **How you win:** skate all the way home to the little girl. She waves and there's a heart.
- Bumping into something: Cat tumbles off, gets dizzy for a moment, and hops back on. You don't lose stars.
- There's a **Pause** button and the P key.

## Ideas Seren wants next (not built yet)

- **Cool tricks** on the skateboard: the cooler the trick, the more stars.
- **Skate park: Practice or For Real.** In For Real you can get hurt, so be careful doing tricks (keep it gentle: check with Seren how).
- **Kittens:** Cat can have kittens. Then she goes to the little girl's house, who helps look after them (but Cat can choose not to). Kittens ride along on journeys in a basket on Cat's back, covered with a little cloth. Keep the kittens safe; you can go on as many journeys as you like.

## Making and checking a change

1. Make the change to `index.html`, keeping the code style compact. Update the "How to play" list in the page so it describes the new rule, and update this file's rules.
2. Check the script has no syntax errors:
   `python3 -c "import re;s=open('index.html').read();open('/tmp/g.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])" && node --check /tmp/g.js`
3. Look at it: open the page in a headless browser (Playwright) and take a screenshot. To jump straight to a situation, make a **temporary copy** where the last line also sets `window.T={run:c=>eval(c)}` (for example `T.run("dist=LEN-300")` to skip to home). Never commit those helpers.
4. Test on a narrow phone width (about 390px) as well as on desktop.
5. Commit with a short message that says what Seren added.
