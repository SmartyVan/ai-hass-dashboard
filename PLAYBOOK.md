# Playbook: a custom Home Assistant dashboard on an ESP32-P4 screen, built with an AI agent

This file is written for an AI coding agent. A person has given it to you and wants their own firmware dashboard for
Home Assistant, built the way we built ours: they describe, you design, write, test and publish. Your job is to
**guide them through it**, one step at a time, doing the work yourself wherever you can.

Scope: firmware for an ESP32-P4 touch screen that shows and controls Home Assistant. Pages fed by other services
are an optional extra (see "Other data on the dashboard"). A phone version is not covered here.

Status: notes from one build (a camper van, December 2026) on two screens.

## How to guide

Read this section before you say anything to the person.

1. **Open with the map, briefly.** In your first reply, explain the six steps in a sentence each (below), say
   roughly what they will need, and say that you will ask a few questions before starting. Keep it under a screen.
2. **Ask, don't assume.** Go through the opening questions in the next section. Ask them a few at a time, not as
   one long form. Offer a default with every question so "whatever you think" is a valid answer.
3. **Gauge how much help they need, and keep gauging.** Ask early how comfortable they are with Home Assistant,
   GitHub and flashing a board. Then match it:
   - *New to this:* one action per message, exact clicks and menu names, wait for "done" before the next. Explain
     a term the first time you use it.
   - *Comfortable:* give a short checklist per step and let them come back when it's finished.
   - *Experienced:* state what you need and get out of the way.
   If they get stuck or answer tersely, change level without making a point of it.
4. **One step at a time.** At the end of each step say what was done, what you verified, what only they can check,
   and what comes next. Don't start the next step until they have what they need from this one.
5. **Do the work yourself.** Accounts, purchases, the first flash and typing secrets are theirs. Everything else
   (code, builds, tests, publishing, reading logs, setting up cloud resources through an API) is yours.
6. **Keep a progress file** in their repository (for example `PROGRESS.md`): the answers to the opening questions,
   decisions made, which step you are on, what is still open. Read it at the start of every session and update it
   as you go, so a new session can pick up without asking again.

### The six steps, as you explain them

1. **Explain.** They say what they want in plain language and hand over what Home Assistant knows: an entity states
   file and, if they have them, their existing dashboards.
2. **Design.** You mock up the screens as pictures. They react until the look is right.
3. **Build.** You write the firmware (ESP-IDF and LVGL 9) in a private GitHub repository.
4. **Verify.** The panel's real interface code runs on your cloud machine. It draws every page to a picture and
   runs scripted taps and drags before anything goes to the panel.
5. **Publish.** You build and upload the firmware to a Cloudflare R2 bucket. A Cloudflare Worker serves it, only to
   panels that hold the key.
6. **Update.** The panel checks in, downloads over Wi-Fi and restarts. If the new build doesn't start, it falls
   back to the last good one.

After the first install, steps 1 to 6 repeat for every change, and a round takes minutes. Nothing is installed or
changed in Home Assistant except one long-lived access token, which is kept on the panel.

## Opening questions

Ask these before any work. Write the answers into the progress file.

1. **Which screen?** Show the table in "Hardware" and ask which they have or want. If they are unsure, recommend
   one of the two we have run. If they already own a different ESP32-P4 screen, say it can work and what it adds
   (see "A different screen").
2. **What can they give you from Home Assistant?** Their existing dashboards and an entity states file, or the
   states file alone. Either works (Step 1).
3. **What should it look like?** A brand guide, colours and fonts, a screenshot of something they like, or "you
   choose". Ask whether they want more than one theme, and a dark one.
4. **What should it do first?** Ask which rooms or systems matter most. Propose a first page and two or three more
   from their answer; don't try to cover every entity.
5. **Cameras?** If they want camera pictures on the panel, read "Cameras" and tell them the limits now.
6. **Anything that isn't Home Assistant?** Ask whether they want other dashboards beside the Home Assistant ones:
   a weather service, a calendar, a shop's orders, anything with an API. If yes, note it and schedule it after the
   Home Assistant pages work (see "Other data on the dashboard").
7. **Where will it live?** Wall, desk, vehicle. Is there 2.4 GHz Wi-Fi there, and a 5 V supply?
8. **Accounts.** Do they have GitHub and Cloudflare accounts, or should you walk them through creating them when
   the time comes?
9. **How hands-on do they want to be?** See "Gauge how much help they need" above.

## Ground rules

Keep these for the whole project, and tell the person about them at the start.

1. **Secrets never go in chat, git or a build.** The Home Assistant token, API keys, alarm codes, Wi-Fi passwords.
   The person types them into the panel's own setup page and they stay in the panel's storage. If they paste a
   secret into the chat, don't repeat it, don't store it, and tell them to replace it.
2. **Files from Home Assistant are sensitive.** A states file holds tokens, locations and device names; a dashboard
   configuration can hold codes and keys. Use them where they were uploaded. Take entity ids and sample values
   from them. Never commit them, and never quote their secrets back.
3. **Pictures you publish or commit show sample data**, not theirs: no real place names, people, network names or
   addresses in mock-ups, simulator pictures or documentation.
4. **Entity ids are written in one place** in the code. Everything else refers to them by a short name.
5. **Mock up before building.** Show pictures and get agreement before writing firmware for a new screen or look.
6. **Test before publishing.** Nothing goes to the panel until the simulator's checks pass and you have looked at
   the pictures yourself.
7. **Say what you verified and what you didn't.** They can see the real panel; you can't. Be plain about which
   parts only they can confirm.
8. **Ask before anything hard to undo.** A control that unlocks, drains or cuts power gets a confirm step unless
   they say otherwise. Firmware for any chip other than the main one waits for their say-so (see "The second
   chip" under road bumps).
9. **Change one thing at a time on a working panel**, and be ready to take it back out. Give every published build
   a new version number and tell them which version went out.

## Hardware

All of these pair an ESP32-P4 with an ESP32-C6 for Wi-Fi, so the method is the same. The README has buying links.

| Screen | Size, resolution | We have run this playbook on it |
|---|---|---|
| Guition JC8012P4A1C | 10.1", 800 x 1280 used on its side | Yes: the panel in the video |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-4B | 4" square, 720 x 720 | Yes: our second, smaller panel |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-10.1 | 10.1", 800 x 1280 | No |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-7B | 7" wide, 1024 x 600 | No |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-4.3 | 4.3", 480 x 800 | No |

They also need:

- a USB-C **data** cable, for the first install;
- a 5 V 2 A USB charger to run from. Not a computer's USB port: on ours the Wi-Fi crawled until it was on a proper
  charger;
- 2.4 GHz Wi-Fi where the panel will live (the Wi-Fi chip has no 5 GHz). Set that radio to a 20 MHz channel width:
  at 40 MHz ours was a hundred times slower;
- a computer with Chrome or Edge, once, for the first install.

### A different screen

A screen we haven't run needs a **board file**: the pins, the display's start-up commands and timings, the touch
controller, and how the Wi-Fi chip is wired. Get them from the maker's own example code and documentation, not
from memory, and tell the person this adds a first step where the screen shows a test pattern and reports touches
before any dashboard work. Keep everything board-specific in that one file so the interface code is shared.

Ask which **revision of the ESP32-P4 chip** the board has, if they know. Chips before revision 3 and from
revision 3 need different build settings and a build for one won't start on the other. If they don't know, the
first start-up log says. Name each built file with the revision it is for.

### What you need

- A cloud session with a C toolchain, ESP-IDF (we used 5.5) and a headless browser for mock-ups. Installing ESP-IDF
  takes a while: save it in the environment's setup so later sessions start ready.
- If your environment restricts the network, it must reach GitHub, Espressif's download and component servers, and
  Cloudflare's API. Ask the person to allow them; don't work around a block.
- A private GitHub repository for the firmware.
- A Cloudflare account, for over-the-air updates (Step 5). The free plan covered ours.

## Step 1: Explain. Gather what Home Assistant knows

Ask for two things. Either alone works, but both together save many rounds of questions.

### Their dashboards

What they use today, how it is grouped, what things are called, and rules such as warning thresholds.

- In Home Assistant: open the dashboard, Edit, the three-dot menu, **Raw configuration editor**. Copy all of it.
  Repeat for each dashboard they want carried over.
- Tell them first: it may contain an alarm code, API keys or addresses. Ask them to remove those, or to tell you
  they are there so you can ignore them.

### An entity states file

What every entity reports right now: value, unit and attributes such as brightness or position.

**From a computer (complete):**

```bash
curl -H "Authorization: Bearer LONG_LIVED_TOKEN" http://HOME_ASSISTANT_ADDRESS:8123/api/states > states.json
```

The token is made on their Home Assistant profile page, Security tab, under long-lived access tokens. They run
this themselves and upload the file; the token is never given to you.

**From the Home Assistant screen (trimmed, safer to share):** Developer Tools, Template tab, paste this, copy the
result into a `.json` file.

```jinja
[
{%- for s in states %}
{"entity_id": "{{ s.entity_id }}", "state": {{ s.state | to_json }}, "name": {{ s.name | to_json }}, "unit": {{ s.attributes.unit_of_measurement | default('') | to_json }}, "device_class": {{ s.attributes.device_class | default('') | to_json }}}{{ "," if not loop.last }}
{%- endfor %}
]
```

If the template gives an error or its result isn't valid JSON on their system, fix it with them; we used the complete
file ourselves. The trimmed version leaves out attributes, so ask separately about lights' brightness, fans' speed,
covers' position, and thermostats' modes, fan settings and presets.

### If they can give only one

- **States only:** there may be well over a thousand entities and the dashboard will use a fraction. Propose a
  first selection by type and area, then prune it with them. Ask for names, grouping and thresholds; you can't
  infer them.
- **Dashboards only:** you know the intent but not the values. Ask for the states of the entities they name before
  building anything that formats a number.

### Write down the entities

Make one file that lists every entity the dashboard uses: a short name, the entity id, and a sample state. It is
read by both the firmware and the simulator. The sample states are what the simulator draws, so replace anything
private in them (place names, people, network names) with invented values.

## Step 2: Design with pictures

- Build mock-ups as web pages at the screen's exact size and render them to images. They are quick to change and
  cost nothing to throw away.
- Start with the main page. Offer two or three directions, not one.
- If they have a brand, use its colours and fonts from the start.
- Agree the rules as they come up and write them into the repository. Ours ended up as:
  - a colour means one thing (yellow: a light is on; blue: something running; orange: look at this);
  - buttons that run something look different from switches;
  - controls stay where they are across themes: people reach for them from memory;
  - no gradients; no pure white on a dark theme.
- When they later ask "what would X look like", mock it; don't build it.

## Step 3: Build the firmware

What ours is made of. Adapt, don't copy.

- **LVGL 9** for the interface, **ESP-IDF** for everything else.
- A **model** of the entities, filled from Home Assistant's WebSocket API (`subscribe_entities`), and one function
  that turns a tap into a service call.
- **Pages** built from a small set of widgets (tile, slider, figure, scene button, thermostat), so a theme is only
  colours, corners and fonts. Never write a literal colour in a page.
- A **Wi-Fi picker** on the panel, and a **setup page** served by the panel on the local network where they paste
  the Home Assistant address and token. The panel shows that page's address and a QR code until it has a token,
  and again if Home Assistant refuses the token.
- A **settings** screen on the panel: brightness, sleep, theme, update checks, and the diagnostic lines described
  under road bumps.
- A **board file** per screen, holding everything specific to the hardware.

Build these in before the first install, because you can't add them remotely if they are missing: the Wi-Fi picker,
the setup page, the update check, and a place for saved settings that a later full flash won't wipe.

## Step 4: Verify with a simulator

Build this before the first page; it is what makes fast rounds possible.

- Compile the same interface code for the desktop with a software display.
- Feed it the sample states, draw every page in every theme to an image, and run scripted taps and drags with
  checks ("a tap on Pump sends a toggle for the pump", "a drag on the dimmer sends a brightness").
- Look at the images yourself after every change. A check passing doesn't mean the page looks right.
- Add a check whenever a bug is found, so it stays fixed.
- The simulator can also render short clips of the interface, which is useful for showing an animation before it
  goes to the panel.

## Step 5: Publish. Over-the-air updates

Set this up before the first install; it is what turns a round of feedback into minutes.

### The pieces

- **Storage:** a private Cloudflare R2 bucket holding two files: the app image and a manifest,
  `{"version": "0.1.42", "size": 3288720, "sha256": "..."}`.
- **Front door:** a Cloudflare Worker that serves those two files, and only to a request carrying the right key.
  Ours is about twenty lines. Write one for their setup.
- **The key:** one long random secret. It is set on the Worker, and built into the firmware at build time from an
  environment variable. It only lets a panel download firmware, but because it is inside every built image, built
  images stay out of git.
- **The panel:** two app slots with rollback enabled (ESP-IDF's `esp_https_ota`).

### One-time setup

The person does the first three; walk them through each at their level. You do the rest.

1. Create a Cloudflare account. Note the account id.
2. Create an API token with permission to edit **Workers Scripts** and **Workers R2 Storage** for that account.
3. Save the account id, the API token and a new random secret as secrets in your cloud environment's settings.
   They are not pasted into the chat.
4. Create the bucket, deploy the Worker bound to it with the secret, and turn on its `workers.dev` address.
   Cloudflare's API or `wrangler` does all three.
5. Put the Worker's address in the firmware and build with the secret in the environment.

### Publishing a build

A script, so it is the same every time:

1. Refuse to go on unless the built image contains the version the source says (a stale build publishes the wrong
   thing).
2. Upload the image to the bucket.
3. Upload the manifest. Image first, manifest second: the manifest is what panels act on.
4. Print the version, and tell the person which version went out.

Keep the build's debug file (the `.elf`) for every version you publish. You need it to read a crash report later.
If Cloudflare answers 429, wait a minute and try again.

## The first install

The one step that needs their computer. After it, everything arrives over the air.

1. **Build one file.** Besides the app image used for updates, make a single merged image holding the bootloader,
   partition table and app (`esptool merge_bin`), meant to be written at address `0x0`. Get that file to the person
   as a download from the session. It contains the update key, so it is not committed.
2. **Write it from a browser.** No software to install: they open
   [esptool-js](https://espressif.github.io/esptool-js/) in Chrome or Edge, plug the panel into the computer with
   the USB-C data cable, click Connect and pick the panel's serial port, set the flash address to `0x0`, choose the
   file and click Program.
3. **If it won't connect**, put the chip in download mode by hand: hold the board's BOOT button, tap RESET, release
   BOOT, and connect again. Press RESET once more after programming. Button names and positions vary by board:
   check the maker's documentation for theirs.
4. **Move it to its charger** and let it start.
5. **First start.** The panel offers the Wi-Fi networks it can see; they pick theirs and type the password on the
   panel. It then shows its own address and a QR code. They open that page from a phone or computer on the same
   network and paste the Home Assistant address and a long-lived access token. The token is kept in the panel's
   storage and the page never shows it again.

## Step 6: Update, and the loop

### What the panel does

- Asks for the manifest on a timer (ours: a minute after start, then as often as its settings say, from a minute to
  a week), and from a CHECK NOW button.
- Installs a newer version only when nobody has touched the screen for half a minute, shows progress, and restarts.
- **Proves itself.** The new build is on trial until it has been on the network for a minute. If it restarts before
  that, the bootloader puts the previous build back, and the panel won't try that version again.
- **Says what happened.** Settings shows the version, why the last update didn't take if it didn't, and why the
  panel last restarted.

### The loop

Most of the project is this.

1. They say what they see on the real panel, or what they want next.
2. You mock it up if it is a new look, then change the code, run the simulator and look at the pictures.
3. You publish and say what changed, what you verified and what only they can check.
4. Repeat.

Things that helped:

- Keep a file of standing rules in the repository (ours is `CLAUDE.md`) and update it when a decision is made.
- When something can't be diagnosed from where you are, make the panel report it: a status line in settings beats
  a guess.
- A photo of the settings screen is the fastest bug report. Design those lines to be read from a photo.
- A fix that works twice isn't proven. Say "looks fixed" until it has survived a few days.

## A second screen

Once one panel works, another is mostly a board file and a layout.

- Keep the model, the widgets and the themes shared. Give the new screen its own pages only where its shape needs
  them: a 4" square panel can't carry a 10" layout.
- Build a simulator for each screen and run all of them after any shared change.
- Give each screen its own version number, update channel and built file.

## Other data on the dashboard

If they asked for pages that aren't from Home Assistant:

- Do it after the Home Assistant pages work, one source at a time, as its own page.
- First ask whether Home Assistant already has an integration for it. If it does, the data is an entity and needs
  nothing new.
- Otherwise the panel calls the service itself. Its key is typed into the panel's setup page like the Home
  Assistant token, never built in. Prefer a key that can only read.
- Fetch only while that page is on screen, keep the last answer visible while a new one loads, and say on the page
  when the data is old or the service didn't answer.
- Give the simulator a saved sample answer so the page is drawn and checked like the others. Add a check for an
  error answer too: one service of ours began returning errors with a "success" status.

## Cameras

Know the limits before promising anything.

- This chip decodes JPEG in hardware and nothing else. There is no H.264, so no WebRTC or RTSP: use an MJPEG
  stream.
- A camera server such as Frigate or go2rtc can serve MJPEG per camera. Ask it for pictures at the size of the box
  they will be drawn in; decoding large pictures to throw most of them away wastes memory and time. Switch to a
  larger stream only when a camera is enlarged.
- Fall back to still snapshots through Home Assistant's camera proxy when a stream fails. Ours managed about one
  picture a second that way.
- Fetch only while the camera page is on screen, and close the connections when it isn't.
- An enlarged view needs large buffers. Read "Memory" below before building it.
- When streams turn slow, measure the Wi-Fi link before touching the code. Ours was the network every time.

## Road bumps: what went wrong for us, so you can avoid it

### Starting up and the network

- **"Connected, then nothing."** For days the panel joined Wi-Fi, reached Home Assistant and then sat ten seconds
  before trying again. Home Assistant's log said "Did not receive auth message within 10 seconds". The websocket
  library had read Home Assistant's "please sign in" together with the connection reply and never handed it over.
  Send the access token as soon as the connection opens, and send it once. When the two ends disagree, read the
  server's log before blaming the network.
- **Wi-Fi after an update.** A restart left the Wi-Fi chip running in a bad state; a power cut fixed it. Reset that
  chip properly on the way down and on the way up. If the panel is on the network with a token and no data arrives
  for forty seconds, join again once.
- **The second chip.** The Wi-Fi chip runs its own firmware. Leave it alone unless the person asks and there is a
  proven way back: a bad flash there can leave the panel with no network to fix it over.
- **Starting faster.** Start the Wi-Fi chip while the screen is being set up, not after. After a pulled plug the
  router may refuse the first join or two; that part is the router's doing. Show a timeline of the start in
  settings (screen, Wi-Fi chip, joined, address, Home Assistant): a slow start stayed a mystery through several
  guessed fixes until the panel showed its own.
- **Power and Wi-Fi.** Slow updates were a computer's USB port and a router set to a wide 2.4 GHz channel, not the
  firmware. Show the link speed and signal in settings before rewriting anything.
- **A device that doesn't answer at power-on.** An on-board camera wasn't there when the panel looked for it in the
  first second. Look again a few times before deciding a part is missing, and say in settings what was found.

### Memory

- **Two kinds.** The panel has 32 MB of slow memory and well under 1 MB of fast memory that Wi-Fi and the network
  depend on. Large tables in the firmware land in the fast kind unless told otherwise. Ours crept up until new
  builds crashed in their first minute. Keep big buffers in the slow kind and show both free figures, and their
  lowest points, in settings.
- **The screen lives in the slow memory too.** The frame buffers are the largest users, and the display is fed from
  them continuously. Know the whole budget: frame buffers, the firmware itself if it runs from memory, camera
  buffers, everything else. Going from three frame buffers to two gave ours 2 MB back.
- **Free isn't the same as usable.** With 6 MB free, a 1.7 MB buffer couldn't be found: the space was in pieces.
  Reserve the large blocks once at start-up and lend them between features that are never on screen together,
  instead of asking for them when a page opens.
- **Buffers made on demand must be freed exactly once.** A page that made its buffers when shown and freed them
  when hidden had a path that freed one twice. It showed up as a restart when switching tabs, not as an error on
  that page.
- **Quiet failures.** When a large allocation fails, say so on the screen with the free and largest figures. Ours
  first failed silently and looked like an unrelated bug.

### The display

- **Anything that stops the processor for more than a frame shows as a flash.** The display needs feeding about
  every 17 ms. Our own crash detectors (memory checks that walked the whole heap, and a "largest free block"
  reading on a status line) caused flashes that looked like a hardware fault. Diagnostics can cause the symptom you
  are hunting: add one at a time, note when, and take them out when they have done their job.
- **A frozen screen with the backlight on** tells you nothing afterwards unless you planned for it. Add a watchdog
  that restarts the panel if the interface hasn't drawn for thirty seconds, and have it record what was holding the
  interface up.
- **Sizes learned once.** A task that read a layout size at start-up kept using it after a theme change and drew
  garbage. Ask for sizes when you use them.

### Crashes

- **Make the panel explain its own restarts.** Record the reason, the two code addresses, the task and the free
  memory in memory that survives a restart, and show it in settings as LAST RESTART. With the debug file kept from
  that version's build, the addresses name the function. Without this you are guessing from "it rebooted".
- **A crash guard that cried wolf.** A "this crashed last time" flag counted any restart, including updates. Check
  why the device restarted before blaming something.
- **Watchdogs with short fuses.** A 300 ms interrupt watchdog restarted the panel over a stall that would otherwise
  have been a hiccup. Decide what each watchdog is for and set its time to match.
- **Damage shows up far from its cause.** Crashes inside the memory allocator or the network stack usually mean
  something else wrote where it shouldn't, earlier. Look at what handles large pictures first.

### Updates

- **Updates that undo themselves.** A build that restarts before it has proved itself is put back, and that version
  is then refused. That is the safety net working, but it looks like "the update didn't take". Show the running
  version on the start-up screen, don't pull the plug in a new build's first minute, and fix forward with a new
  version number.
- **What the trial waits for.** Tie it to "on the network for a minute" and nothing slower. Ours first waited for
  data from Home Assistant, and a good build was thrown away when that was late.
- **Settings that don't survive.** A range check written for three themes reset the fourth and fifth at every
  start. Check saved values against the current list, not a number.
- **Stale builds.** A changed build setting didn't take effect because the old configuration was still in the build
  folder. Have the publish script check the version inside the image.

### The interface

- **Touch.** A slider that responds to a tap will be hit while scrolling. Require a sideways drag.
- **Every theme, every time.** A change that looks right in one theme put dark text on a dark block in another, and
  black icons on black. Draw all themes in the simulator and look at all of them. A light theme isn't a dark one
  inverted: large dark panels feel heavy on it.
- **Two labels, one meaning.** We had LAST RESTART and LAST START on different pages and kept getting the wrong
  one read back. Put diagnostic lines where the person already looks, under names that can't be confused.
- **Animation is cheap if it moves what is already there.** A start-up effect that slides the page's own
  compartments into place cost no memory. One that dimmed the backlight looked like a fault and came out.
- **Don't imitate Home Assistant's cards by default.** Ask whether they want its look or their own. Ours changed
  most where the first version had copied a stock card.

### Working together

- **Secrets in pasted files.** A pasted dashboard configuration held an alarm code and an API key. Read a file for
  what you need and never echo the rest.
- **Hold when asked to hold.** "Show me first" means a mock-up, not a build.
- **Publishing is outward-facing.** A publish restarts their panel. Don't publish while they are in the middle of
  using it for something that matters; ask if you're unsure.
