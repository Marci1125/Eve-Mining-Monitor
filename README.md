# EVE Mining Monitor

**Your mining fleet, together in one window.** EVE Mining Monitor reads local EVE Online Gamelogs to track mining yields, estimate each ship’s cargo and warn when something needs attention. Plan a belt, follow a rock, compare fleet output and review mining history across all your accounts.

**V3.1.21 · Windows and macOS · English and German Gamelogs**

![V3.1.21 fleet overview with neutral pilots, cargo gauges, Raw and Actual volume rates, boost estimate and tracked rock](screenshots/v3121-overview.png)

| Platform | Download | Start |
| --- | --- | --- |
| Windows | [V3.1.21 Windows ZIP](https://github.com/Marci1125/Eve-Mining-Monitor/releases/download/V3.1.21/EVE-Mining-V3.1.21-Windows.zip) | Extract the full ZIP and run **EVE-Mining.exe**. No separate Python installation is needed. |
| macOS | [V3.1.21 macOS ZIP](https://github.com/Marci1125/Eve-Mining-Monitor/releases/download/V3.1.21/EVE-Mining-V3.1.21-macOS.zip) | Install **Python 3.12 with Tk**, extract the ZIP and open **Start EVE Mining.command**. The first launch creates a local environment and installs the audio dependency. |

[Latest release and downloads](https://github.com/Marci1125/Eve-Mining-Monitor/releases/latest) · [V3.1.21 release notes](https://github.com/Marci1125/Eve-Mining-Monitor/releases/tag/V3.1.21) · [All releases](https://github.com/Marci1125/Eve-Mining-Monitor/releases) · [Python for macOS](https://www.python.org/downloads/macos/)

Already using the monitor? **Update in your existing program folder** to keep your profiles, settings and history. See [Updating and sharing](#updating-and-sharing).

## User guide

[First launch](#first-launch) · [Fleet profiles](#fleet-profiles) · [Skills and fittings](#skills-and-fittings) · [Fleet overview](#fleet-overview) · [Sessions](#sessions) · [Reprocess](#reprocess) · [Mining Ledger](#mining-ledger) · [Belt and Rock Tracker](#belt-and-rock-tracker) · [Industry Index](#industry-index) · [Prices / Janice](#prices--janice) · [Alerts](#alerts) · [Display Style](#display-style) · [Languages](#languages) · [Updates](#update-notifications) · [Reports and imports](#reports-and-imports) · [Updating and sharing](#updating-and-sharing)

### Recent additions

- Manual mining skills and standard ORE fittings, with yield and cycle previews and matching crystal information.
- **Raw / Actual m³/h** on the main screen.
- A combined **Belt / Rock** window with grouped asteroids, live remaining quantities, rock ETA, reprocessing values and fitting-based forecasts.
- Ledger waste statistics, historical log imports and saved session price snapshots.
- Automatic Jita product prices at startup, plus a manual **Update price** button.
- Industry Index tracking with a compact **Maintenance (50%)** option.
- Updates in the same folder and diagnostic reports.

The README explains the current tool. Version-by-version changes and downloadable packages are kept under [Releases](https://github.com/Marci1125/Eve-Mining-Monitor/releases).

## First launch

Extract the full ZIP into a writable folder. Open the Windows EXE or macOS launcher. If macOS prevents opening a downloaded launcher, review it in **System Settings → Privacy & Security** and use the system’s **Open Anyway** option if you trust the download.

The guided tutorial highlights the controls you need to use, including the Gamelogs folder, pilot import and individual or bulk ship editing. It then introduces the overview and Options tabs. Use **Back** to revisit a step or **Skip tutorial** to configure the tool yourself. The Reprocess tutorial example uses sample mining data. You can replay the guide under **Options → Languages → Restart Tutorial**.

If you already used an older version and started with an empty installation, choose **Import profile** and select your previous program folder. Updating the existing folder is the simpler route for future updates.

![First-run tutorial highlighting Options in V3.1.21](screenshots/v3121-tutorial-start.png)

## Fleet profiles

1. Open **Options → Fleet profiles** and click **Log folder…**. Select the **Gamelogs** folder containing EVE’s session `.txt` files. **The path field must not be empty.** A common Windows location is `C:\Users\<your name>\Documents\EVE\logs\Gamelogs`. Yours may be inside OneDrive or use a localized Documents folder. On macOS, select the folder used by your EVE installation.
2. Click **Add pilots from logs**. If no pilots appear, check the selected folder and start EVE to generate a Gamelog.
3. Enter each ship’s class, **actual in-game mining hold capacity**, number of active lasers and **raw unboosted cycle time**. Use **0** for automatic cycle learning; set lasers to **0** for a boost-only pilot. Capacity depends on your ship and skills, so use the value shown in EVE.
4. Choose **ICE** or **ORE**, name the profile and click **Save and activate profile**.

Keep separate saved profiles for your different fleets. Selecting a profile changes the expected setup; the monitor does not read your fitted ship from the game.

![Fleet profiles with a configured example Gamelogs path and six selected miners](screenshots/v3121-fleet-setup.png)

### Edit several pilots together

Select several rows with **Shift** or **Ctrl** (**Command** on macOS), then click **Edit selected**. Apply the same ship, capacity, lasers, cycle time or fitting to the selection at once. **Blank bulk-edit fields keep each pilot’s existing value.** Click **Apply**, then **Save and activate profile**. Double-click one row to edit that pilot alone.

The cargo notification threshold is saved automatically and applies across profiles. Optional auto-reset after unloading is also configured here; see [Fleet overview](#fleet-overview).

## Skills and fittings

**Options → Skills** lets you enter mining skills manually for each character. Select one or several pilots and click **Edit skills**. Levels run from 0 to V; **?** means unknown. **Set all V** is available for a max-skilled setup. Skills apply to that character across profiles. No EVE login is required.

![Manual character skills for the example fleet](screenshots/v3121-skills.png)

In **Fleet profiles → Edit selected**, configure the **Standard ORE fitting**:

- A compatible **Miner I / II**, **Strip Miner I** or **Modulated Strip Miner II**.
- Number of **Mining Laser Upgrades** and their shared technology, **I** or **II**.
- **Mining Survey Chipset**, and supported Highwall / Michi implants.
- **Type A or B crystals**, with technology I or II, when using Modulated Strip Miner II.

The preview shows regular m³ per laser, unboosted cycle time, yield per ship cycle and theoretical critical bonus information. **Use calculated raw cycle** copies the calculated cycle into the raw-cycle field; previewing a fitting alone does not overwrite that field.

![Bulk fitting editor with Type B crystals, yield preview and Use calculated raw cycle](screenshots/v3121-fitting.png)

This is a standard ORE setup calculation. ICE, Abyssal modules and unsupported bonuses still need manual values. Cargo capacity remains the actual capacity you enter. The Belt / Rock window also displays the matching crystal family for recognized ore.

## Fleet overview

Choose your active profile and **ICE** or **ORE**. Each pilot shows cargo, free space, an estimated time to fill, recent yield and status. **Miners free** shows free / total capacity for active miners and excludes boost-only ships. In ICE mode it uses whole blocks. **Expand** adds cycle details; **On top** keeps the window visible over other applications.

- **Cargo:** mined units are converted to volume. Logged compression reduces their occupied space. In ICE mode, a hold is shown as 100% when another whole block will not fit: for example, 44 blocks in a 44,269 m³ hold.
- **Colors:** green for normal cargo; yellow for a critical yield for 30 seconds; orange at your configured cargo warning threshold; red at 95% or when another ice block will not fit. A short highlight identifies a new cargo alert.
- **Recent yield:** a **+quantity** appears for five seconds and includes critical bonus units. Gauges temporarily show it in place of the percentage.
- **Boost and ETA:** learned from observed log intervals, including boosts from someone outside your profiles. Small ORE yields of 50 m³ or less count toward cargo and income but are filtered from laser-cycle learning to reduce drone interference.
- **Manual correction:** use a pilot’s **Reset** after unloading that hold, or **Reset all** after unloading the fleet. Right-click a pilot to enter or confirm actual cargo; on macOS, use secondary click / Control-click. Jettison and ship-to-ship transfers need a manual correction because these moves are not recorded in the required mining logs.
- **Optional auto-reset:** looks for mining, following another ship in warp and a matching hangar notification. Final mining ticks within ten seconds of the warp are allowed. It assumes the entire hold was emptied. Check the counters if your unloading differs from this sequence.

### Raw and Actual m³/h

The main screen shows **Raw x | Actual y m³/h**:

| Value | Meaning |
| --- | --- |
| **Raw** | The configured fleet’s theoretical **unboosted regular laser yield**. It stays fixed when boosts, crits or drones change. Complete supported fittings and skills are needed for a calculated reference. |
| **Actual** | Volume mined by the current enabled fleet in the current mode over the last **five minutes**, including crits and drones, excluding waste. It divides by unpaused time, so unloading and short interruptions affect it. |

The Actual window starts fresh on program restart, profile activation or mode change. Before five minutes have elapsed, it uses the elapsed window. A paused session shows zero Actual. The figures refresh once a minute and when relevant setup or session state changes. Raw and Actual can differ substantially under strong boosts or frequent crits.

## Sessions

**Pause session** and **Resume session** control active time. The monitor automatically pauses after five minutes without mining and resumes on the next yield. **New session** archives the previous mining totals in **Session Logs**, clears the session totals and timer, and keeps cargo counters and the Index tracker.

The overview shows session value, mined units, estimated ISK/h and a short rate trend. ISK/h uses the **BUY value of reprocessed products at 90.63% yield, before fees**. It refreshes once a minute and when session or pause state changes. The m³/h display does not change this valuation method.

Closing a session with **New session** also saves a price snapshot for historical comparison in the Ledger.

## Reprocess

Open **Reprocess** to see everything mined in the current session, including material already unloaded. Set your reprocessing yield and click **Calculate / refresh**. Recipes cover supported ore, moon ore and ice. The estimate uses complete batches and whole output units, and lists leftovers or unsupported materials.

Both tables show item icons, quantities, volume and available BUY / SELL values. Custom BUY overrides take priority over market quotes; bundled samples are a fallback. The mined-material table uses compressed equivalents for input price comparison. Product values determine the reprocessing estimate and mining income.

![Reprocess window showing mined materials and estimated products](screenshots/v3121-reprocess.png)

## Mining Ledger

The **Ledger combines all tracked pilots**. Its default range is **seven days ago through today, UTC (GMT+0)**. Edit **From (UTC)** and **To (UTC)** or use **Current session** to switch to the active session, even across midnight. Click it again to return to the date range.

Choose **All materials**, **Ice materials**, **Ore materials** or one material. Moon ore belongs to **Ore materials**. The filter applies to the charts, rows and totals.

![V3.1.21 Ledger with colored material bars, icons, critical bonus highlights, waste and historical valuation columns](screenshots/v3121-ledger.png)

### Charts and totals

The horizontal chart shows **every material** in the selection, sorted by quantity, with an icon and a consistent color. Longer lists can be scrolled within the chart. The daily chart uses the same material colors.

Total bar length includes critical bonus units. The bonus portion is highlighted at the right: **yellow for ice**, **turquoise for ore**. Hover for quantities and bonus information.

The summary includes total units, recorded crits, bonus units, **total m³** and **estimated reprocessed BUY value**. Table columns include:

| Column | Meaning |
| --- | --- |
| **Crits / Bonus units** | Logged critical events and their additional yield. |
| **% extra** | Bonus units divided by regular mined units. This is additional yield, not critical-hit probability. |
| **Waste units / % waste** | Logged residue and its ratio to the regular mined quantity covered by waste tracking, excluding crit bonuses. Waste depletes a rock but does not enter cargo. |
| **Est. reprocessed BUY** | Value using current prices and 90.63% reprocessing yield, before fees. |
| **Recorded BUY** | Value from the price snapshot saved when that session was closed. |
| **Price change** | Change when the same original session product quantities are valued at current prices. |

Current estimates pool each material’s complete batches within the selection, then allocate values to dated rows by quantity. Recorded values use the original session batches, so their grouping can differ. **—** means unavailable information; **\*** marks incomplete coverage. Older history can have no waste or critical statistics and no recorded price snapshot. Missing coverage is not treated as zero waste.

### Import old logs

Click **Import old logs** to recover history and available waste from existing Gamelogs. Imports avoid duplicate events and enrich matching recorded history where possible. Uncertain overlaps are skipped. This does not add old mining to live cargo or the current session. Only log files that still exist can be recovered.

## Belt and Rock Tracker

Open **Belt / Rock** from the main screen. **Overview** brings the remaining belt, grouped asteroids, tracking and forecasts together. **Belt Scan** is where you paste survey data.

![Belt and Rock overview with remaining-volume bars, grouped asteroids, tracking and forecast table](screenshots/v3121-belt-overview.png)

### Load a belt scan

In **Belt Scan**, paste copied survey rows for an ICE or ORE belt and click **Load scan**. The scan supplies individual asteroids for the current mode. Loading a different scan replaces that mode’s rock list, so use a fresh survey when you want to replace the tracked belt.

![Belt Scan tab with survey rows, Load scan and reference controls](screenshots/v3121-belt-scan.png)

Asteroids are grouped by material. Expand the ore or ice you want to mine; collapsed groups show total quantity, volume and value. Rows include reprocessed BUY and **ISK/m³**, using the product prices rather than EVE’s local-market estimate. Missing recipes or prices can make values partial. Future crits and waste are excluded from scan value.

### Track an asteroid

Click a rock’s **star** to track it. Aim all tracked miners at that same rock. Matching regular yields and logged waste reduce its remaining amount; crit bonuses add cargo without reducing the rock. A depleted rock disappears from the list, and the overview bars and group totals adjust.

The selected rock’s remaining quantity and **estimated time left** appear below the boost on the main screen. ORE tracking uses **m³**; ICE uses **units**. Rock ETA uses recent matching regular yield and waste, excluding crits. It needs enough fresh data and can show learning or paused states.

**Manual tracking (separate target)** is available below the list. Enter remaining ORE volume or ICE units; the first matching regular yield identifies the material. This creates a separate target rather than selecting a survey row.

Tracking assumes your logs cover the miners depleting that rock. Other players, mining several rocks at once, travel and missing logs can make the estimate inaccurate. Low-rock and depletion sounds are configured under **Options → Alerts**.

### Reference scans and remaining percentage

**Use scan as 100%** saves a reference for the current mode. Paste a later complete scan from the **same belt** and use **Compare scan**. Blue shows the remaining portion; grey shows the depleted portion. The tool flags missing reference materials or quantities exceeding the reference.

This is a comparison with an observed scan, not a verified CCP spawn size. Save a fresh, complete scan of your belt for a useful baseline. References are kept locally for ICE and ORE.

### Belt time estimate

Under **Overview → Belt time estimate**, choose a forecast boost, enter fleet downtime per unload and click **Calculate**. The calculation uses the **currently remaining rocks**. It shows regular fleet yield, expected cargo, fleet loads, unloading stops and mining / total time.

- Complete supported ORE fittings and skills provide a mathematical regular-yield reference. Historical logs supply observed critical bonuses when available; otherwise the fitting calculation provides the supported theoretical bonus assumption.
- ICE and incomplete ORE fitting setups use qualifying historical log samples. ICE uses complete cargo fills; ORE uses continuous mining samples. This fallback needs at least three qualifying samples.
- **Waste speeds rock depletion without filling cargo. Crits fill cargo without depleting the rock**, so they can add unloading stops. Small drone yields retain their observed contribution.
- **Observed** uses suitable recent stable cycle samples. Reference boost choices let you compare different cycle speeds. Click **Estimate details** for the data source and assumptions.

| Reference boost | Assumed setup | Cycle reduction |
| --- | --- | --- |
| Porpoise | Max skills, Burst II, mindlink, core off | 38.67% |
| Orca | Max skills, Burst II, mindlink, T2 core active | 46.49% |
| Rorqual | Max skills, Burst II, mindlink, T2 core active | 61.52% |

The comparison changes cycle speed while keeping the assumed critical bonus and observed drone rate fixed. It assumes empty holds and fleet-load equivalents; it cannot predict individual future crits or exact unload timing. The estimate is a snapshot: recalculate after changing the setup or remaining belt.

## Industry Index

Click **Index** to enter the level whose bar is currently filling and its percentage from EVE, then **Sync from EVE / Start**. For a transition from level 3 to 4, choose **4**. The main screen shows estimated progress and m³ remaining.

![Industry Index controls with the Maintenance checkbox and transition-volume table](screenshots/v3121-index.png)

| Transition | Normal volume |
| --- | ---: |
| 0 → 1 | 1,500,000 m³ |
| 1 → 2 | 1,500,000 m³ |
| 2 → 3 | 3,000,000 m³ |
| 3 → 4 | 6,000,000 m³ |
| 4 → 5 | 12,000,000 m³ |

Use **Maintenance (50%)** when the current target needs half the normal volume. It changes the selected transition and its table row; the next level returns to the normal volume. This is a manual choice. The monitor cannot detect the system’s maintenance state or downtime result. Resync the in-game percentage when changing the setting.

The model counts new mining by your tracked pilots, including critical yield, at uncompressed volume. It does not account for waste, index decay or other players. Pause it if you mine elsewhere. These are community-derived estimates, not live CCP index data; compare with EVE and resync when needed.

## Prices / Janice

**Options → Prices / Janice** lists the **38 supported reprocessing products** used for valuation, including minerals, isotopes and moon materials. You do not need a compressed-ore price for each mined material to calculate reprocessing value.

![Prices tab showing startup price updates, Update price and the product list](screenshots/v3121-prices.png)

### Automatic Jita prices

Enable **Update prices on startup**, or click **Update price** to refresh once. Prices come from CCP’s public ESI market data for **Jita 4-4**: highest station BUY, and lowest station SELL when available. There is no continuous background price polling.

ESI cache times are respected, so clicking again may confirm the cached data rather than obtain a new market snapshot. Failed requests keep existing prices; missing quotes can leave estimates partial. Custom BUY overrides take priority over ESI, with bundled Janice samples as a fallback.

**Last Price update** records a successful refresh, including a valid cached response, or a manual import. It turns red after seven days. It does not imply that CCP generated every underlying quote at that moment; quote timestamps remain separate. An unsuccessful refresh does not advance the date.

### Manual prices and Janice

Click **Export price item list** to create `Reprocessing-products.txt` beside the app. Appraise that list in Janice, copy the **Item / Amount / Volume / Buy / Sell** rows and use **Paste price set…**. This import uses the **BUY** values. Double-click a product to set a custom BUY override; leave the override blank to remove it.

The export contains the supported products actually used for reprocessing valuation. Placeholder products without usable Jita prices are excluded. Session price snapshots preserve the historical quotes when you close a session; see [Mining Ledger](#mining-ledger).

## Alerts

**Options → Alerts** offers enable, sound selection, test and volume controls for:

- Cargo reaching your configured threshold.
- Incoming attacks recorded in the logs.
- Persistent irregular mining / a ship needing attention.
- Low remaining rock quantity.
- Rock depletion.

The ship-attention sound waits for four consecutive estimated cycles of irregular activity to reduce brief false alarms. Boost-only ships are excluded from mining expectations; regular activity clears the irregular state.

Click **Save alert settings** to apply changes. Add your own MP3 or WAV files to **Sounds**, then **Refresh sounds**. Cargo threshold is under **Fleet profiles**; low-rock threshold is under **Alerts**. Audio uses bundled or local files and does not rely on Windows notification sounds.

![Alert selection, volume and testing controls](screenshots/v3121-alerts.png)

## Display Style

Choose **Options → Display Style → Bars, Gauges or Fleet Strip**, then **Apply display style**. All three share the same tracking and alerts. Gauges show compressed cargo as a dashed grey segment. Fleet Strip fits many pilots into compact tiles; hover for details. Reset and right-click cargo correction remain available.

![Display Style tab with previews of all three layouts](screenshots/v3121-display-style.png)

<details>
<summary>See Bars and Fleet Strip</summary>

![Bars layout with cargo and ETA](screenshots/v3121-bars.png)

![Fleet Strip layout with compact pilot tiles](screenshots/v3121-strip.png)

</details>

## Languages

Under **Options → Languages**, choose **English** or **Deutsch** and restart to apply the interface language. English and German Gamelogs are recognized automatically. Other log languages are not currently supported. **Restart Tutorial** replays the guided setup.

<details>
<summary>Language settings and Restart Tutorial</summary>

![Languages tab with Restart Tutorial](screenshots/v3121-languages.png)

</details>

## Update notifications

The monitor checks this repository’s **latest published GitHub Release** at startup. Startup checks are enabled by default and can be disabled under **Options → Updates**. **Check now** runs a manual check.

When a newer version is available, **View update** and the clickable main-screen version label open its release page. Download the package for your platform and follow the instructions below. The monitor **does not automatically install** the update.

![Updates tab with installed version, startup check and same-folder instructions](screenshots/v3121-updates.png)

Checks run in the background and use GitHub’s public Releases API. Connection failures are reported in the settings.

## Reports and imports

**Options → Reports → Export report…** creates a diagnostic ZIP with a mirror of the Gamelog content read during the current session, plus version and timing information. It can help investigate parsing, cargo or activity problems. **Reports can include character names and other logged messages.** Review them before sharing; nothing is uploaded automatically.

![Reports tab with diagnostic export and Import profile](screenshots/v3121-reports.png)

**Import profile** is available for an empty installation. Choose an older program folder to copy profiles, settings, prices, sounds and saved sessions; the original folder is kept. The optional history recovery reads Gamelogs that still exist. You can also import historical logs separately in the Ledger.

## Updating and sharing

1. Close EVE Mining Monitor.
2. Download the new ZIP for Windows or macOS and extract it to a temporary location.
3. Copy the **contents of the ZIP’s `EVE-Mining` folder** into your existing program folder. Replace the program files. **On macOS, merge the contents; do not replace the entire existing folder.**
4. Start the monitor from that same folder.

Keep these personal files and folders:

| Item | Contains |
| --- | --- |
| `EVE-Mining.python-state.json` | Profiles, configuration, cached prices and current state. |
| `Session Logs/` | Saved and imported mining history. |
| `Import Backups/` | Backups created during imports. |
| `Sounds/` | Your custom sound files. |

Official share packages do not contain your personal profiles or mining history. **Share the original release ZIP**, rather than zipping your used program folder. Packages include checksums and third-party license notices.

### Data and connections

The monitor reads your selected **local Gamelogs** and stores its own data in the program folder. It does not control EVE, log in to your character or require EVE credentials. Optional price refreshes contact CCP’s public ESI API; optional update checks contact GitHub. Both startup checks can be switched off. Opening an update uses your browser.

The Windows package includes its runtime and extracts it into a temporary directory at launch. On macOS, the launcher uses installed Python 3.12 with Tk; first launch creates a local `.venv` and installs the pinned audio dependency from PyPI. Reprocessing data and item icons come from CCP’s static data and EVE Image Server.

All guide screenshots show the **V3.1.21 public interface**, with neutral pilots and **illustrative mining and price data**. They demonstrate the controls, not current market quotes.
