# I Am Lina

A tortoise chaos game for Adam's niece and nephew. Three.js and cannon-es, no build step, runs in Safari on an iPad.

You are Lina, a very small tortoise in a very big cartoon house. Her best friend Strawberry has gone missing, and Uncle Adam is acting funny.

## The story

Ten chapters, each with a new place, new missions, a short opening and ending, and a hat to win. Three missions are open at a time. When all but one are done, the chapter's big finale opens.

1. **Where is Strawberry?** Living room and playroom.
2. **Something Smells Yummy.** Kitchen and office, and Oskar's Pizza.
3. **The Garden Gang.** Tony and Joey the cats, the pond, the trampoline, a dino dig and the tree house.
4. **Up the Big Stairs.** Upstairs opens.
5. **The Secret Under the Garden.** Digging, an RC car, and what everyone was hiding.
6. **The Rumble Below.** The lights go out, the sparks lead to the basement, and a toy Empire has taken Beep.

After the story: a clubhouse to decorate, 30 hidden golden stars, Chaos Rush score runs with medals, and a trophy shelf.

## How to play

- Left thumb: walk (the stick appears where you touch). Right side: JUMP, GRAB/THROW and SHELL. Drag the world to look around. Keyboard: WASD or arrows, space for shell.
- Knock things over and smash them. Bonk Uncle Adam (cartoon slapstick: he spins and lands dizzy) and he turns red and chases Lina. Getting caught costs a heart. In her shell he cannot touch her.
- Lettuce heals hearts, squash fills shell energy, strawberries make her fast, apples make her jump higher. Leaf coins buy shells and patterns in the shop.
- Chapter 6 opens the basement. Halfway down the stairs the house turns into a huge imagined world: marching patrols, giant walkers, dinosaurs, a train and a five-room dinosaur RV to walk around in, and a starfighter to fly. Finished missions show up as figures downstairs and as toys in the playroom. Down there SHELL becomes SABER and GRAB becomes FORCE (pull, then throw). Force sparks from side quests level the powers up in Menu, Force powers.
- Chapters 7 to 10 finish the basement story with 31 more missions: go undercover at the Empire's school, make friends with the dinosaurs, find the rebels behind the fireplace, and pull the Big Plug. There is a speeder and a stegosaurus to ride.
- Menu: Storybook (chapters and missions), Shop, camera view, Music, Sound, Trophies, and Tell us.
- Progress is saved on this device. Saves from before the story existed keep their coins and finished missions.

## The code

Everything is in `index.html`. To jump around it, search for `// ----------`, which starts each section. Missions are added with `defineMission({...})`, and the story text is in `CHAPTERS`.

Run locally: `python3 -m http.server` in this folder, open http://localhost:8000 (WASD or arrows, space for shell).
Live: https://abroniewski.github.io/i-am-lena-game/

## Analytics

PostHog (EU, project **the-lab**) with `site: i-am-lena`. No autocapture, no session replay, and feedback **text** is never sent (mood only). Disabled on localhost.

**Filter kid analytics with `is_test = false` (or `traffic = live`).** Agent / Cursor / Claude browser runs against the live URL should open with `?agent=1` (persists on that browser). `?dev=1` / `?test=1` marks local-style QA. Auto-detect also sets `traffic=agent` when `navigator.webdriver` or headless UAs show up. Past “full clear” sessions without this flag (e.g. Mac Safari endgame tests) should be treated as non-kid / agent noise.

### Players (required)

Every launch asks **What is your name?** (free text — anyone can play). The last name is pre-filled so the same kid can tap **Let’s play!** quickly.

- **Identity = device.** Each browser/iPad gets a stable `device_id` in localStorage. PostHog `identify`s as `i-am-lena:device:{device_id}`, so two iPads stay two people even if both type “Oskar”.
- **Name = label.** Every event also carries `player` (slug) and `player_name` (as typed), so you can filter “Oskar’s iPad” vs “Clara’s iPad” in analytics. Changing the name updates the label on that device; it does not create a new person.
- Also on every event: `play_id` (one play stretch). Change mid-session with the **👤 Name** button, or open with `?player=YourName`.

### Session model

Each play stretch gets a `play_id`. Events:

| Event | When |
|-------|------|
| `session_started` | Player selected, tab becomes visible again, or load with a saved player |
| `play_heartbeat` | Every 60s while the tab is visible — includes running action counts + `duration_s` |
| `session_ended` | Tab hidden / page unload — full summary: jumps, shells, grabs, throws, catches, bonks, breaks, coins earned, missions completed, `duration_s` |

### Gameplay events

| Event | Notes |
|-------|--------|
| `$pageview` | Load |
| `player_selected` | Gate / switch / `?player=` |
| `mission_complete` | `mission`, `done`, `total`, `reward` |
| `all_missions_done` | Full clear |
| `chapter_started` / `chapter_finished` | `chapter`, `title` |
| `missions_opened` | Mission board |
| `shop_opened` / `shop_purchase` | Purchase includes `kind`, `item`, `price` |
| `view_changed` | Camera mode name |
| `control_used` | `shell`, `grab`, `throw` (jumps are counted in session summaries only) |
| `prop_broken` | `kind` (vase / lamp / …) |
| `adam_bonked` | `how` shell\|throw, `from_rafters` |
| `adam_chase_started` / `adam_chase_ended` | Mad chase window |
| `caught_by_adam` / `returned_to_start` | Scoop + reset |
| `garden_entered` | First time into the garden this load |
| `food_eaten` | e.g. lettuce |
| `bug_hunt_started` / `bug_hunt_finished` | `result` won\|timeout |
| `feedback_opened` / `feedback_mood_picked` / `feedback_sent` / `feedback_dismissed` / `feedback_share_result` | Mood only; note body never sent |

Every custom event also gets `device_id`, `player`, `player_name`, `play_id`, `coins`, `missions_done`, `missions_total`, and `active_missions` when the game has started.

**How to read it:** break down by `device_id` (or PostHog person) for true per-iPad history; use `player_name` to see which kid that device usually belongs to. Same name on two devices stays two people. Clearing site data on an iPad creates a new `device_id`. Localhost sends nothing.
