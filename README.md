# Honda e Dashboard

The website of Honda e Dashboard, an Android app that reads a Honda e's traction battery through a Bluetooth OBD-II adapter: live power, the state of the pack and its 96 cells, and every charge as a curve.

Website: https://morvy.github.io/hondae/

This repository holds only the published website; it is generated and pushed by a deploy script from the app's own repository, so changes made here are overwritten on the next deploy.

Honda e Dashboard is an independent app, not affiliated with Honda Motor Co., Ltd.

## Changelog

### 2.11.2 - 1 January 2027

Switch between the left and right battery lines, swipe the grid to change views and tap a cell for details. Tap a battery history point or export all charges or qualifying samples as CSV. Drag along a charge curve to compare power with pack temperature, inlet temperature or highest cell voltage. See energy supplied and stored per charge. Tap a month’s energy totals for AC and DC efficiency. New indicators show reduced regen and whether the car or station limits charging.

### 2.11.1 - 26 December 2026

Drive log: a month's energy and consumption now count regen, as each drive's own figure does, so they read lower. A drive's page has a table of where the energy went: drive, aux (cabin climate, 12 V, pack heating) and regen apart, in kWh and per 100 km. It also shows where cruise control was on. TPMS compares left and right tyres by finer wheel counters, with fewer false oranges; press "I've set the pressures again" once to switch it on.

### 2.11.0 - 25 December 2026

Rows in landscape now go up to 16 and hold on the car's screen too. In a low tile the name or bar gives way; the number is no longer cut, also with a larger system font. Battery health › History: TEMP EVER shows the real extremes, parked time and AC charges are complete, and new cards show the coldest and warmest use, the longest, coldest and hottest stand, time charging, charges started under 20 % or ended over 90 %, pre-heating and main relays. Stored capacity adds the cell resistance.

### 2.10.0 - 25 December 2026

Battery health › History now shows what the battery has counted since new: AC and DC charges, how long it was on each time, how warm, and how long the car stood at each charge and temperature. REGEN no longer lights in reverse. 12 V is now the battery's own figure, also for parks: about 0.3 V higher, with two decimals. 12V BACKUP became 12V BATT. The false "34 h to full" as a charge starts is gone. Insulation shows ≥ 1000 at its top. Harness figures moved to Vehicle information.

### 2.9.1 - 22 December 2026

When the app misses a charge, its question now keeps up: come back to a fuller battery at the same place and it asks about the new level, not the old one. If you drove between two missed charges, it asks about both, the latest first, so neither is lost. A missed charge you save now also keeps the odometer.

### 2.9.0 - 22 December 2026

Rows are now a number you pick in Settings; tiles always fit it, dropping small text first. A long tap on a tile works even if your finger moves a little. The graphs on a drive's page have scales. The tyre watch keeps what it learned on short drives, and the Tyres tile learns with the TPMS page hidden. A missed charge you save shows in the list at once. Stored capacity shows every value your car keeps, oldest first, and the right one as now.

### 2.8.0 - 17 December 2026

Tap a drive in the Drive log to open its own page: the route on a map, coloured by what each stretch used, with the start and end left off so your home stays private; the drive's figures; where its energy went, split into driving, cabin climate, 12 V and pack heating; and speed, power, height and SoC along the way. Tap the map to see it full screen. A new Map style setting in Settings › Theme picks the look of every map, the parked car on My Honda+ included.

### 2.7.0 - 16 December 2026

A new Tyres tile puts the tyre watch on the dashboard: the car from above with the worst tyre's pressure, or all four, so a soft tyre shows without opening the Tyres page. A tyre turns orange at 7 % below the pressure you set and red at 15 %, well before the car's own warning; the Tyres page uses the same limits. On the newer Android Auto, the car dashboard now fits above its dock instead of under it.

### 2.6.1 - 10 December 2026

With the phone on its side, the dashboard now fills the whole screen: the status bar, the navigation bar and the app's own bars step aside, so the tiles get the room. Swipe in from an edge to see the system bars for a moment, long-press a tile to edit, or swipe sideways to another page, where the bars come back.

### 2.6.0 - 10 December 2026

My Honda+ settings have a new Bluetooth & Digital Key group: near the car, Lock and Unlock go over Bluetooth, with Charge lid and Close windows beside them, and Digital Key lets the phone unlock and start the car with a tap and your Start PIN. A dashboard tile's gauge bar can now fill to another reading, such as a charge bar on the 12 V tile. The Drive log can import drives exported from evDash; they appear in the list marked EVDASH.

### 2.5.3 - 2 December 2026

A park in which the car heated or cooled its cabin before your drive is marked pre-heated or pre-cooled on the Battery page's Parks list, with the cabin temperature and the energy it used, instead of being reported as a battery drain. A charge that ended while the app was not connected now shows the battery temperature at its end, not the one from its start.

### 2.5.2 - 2 December 2026

Times follow your phone's 24-hour setting on the 12 V, ABRP, My Honda+ and Vehicle information pages. The 12 V page shows your latest drive, at the time it ended, without opening the drive log first. With the car off, Range by charge shows the car's figure for the climate both ways instead of a dash.

### 2.5.1 - 1 December 2026

Range by charge draws the car's range with the climate on and off as two lines, so switching the heating no longer bends it, and My Honda+ fills both when connected. Before your first drive the graph uses consumption since the charge. In landscape the tile designer shows your whole dashboard beside its settings, scrolling as the dashboard does. Weak cells shows each line's weakest cell at every reading on a % scale, and when it fell behind once readings cover 1,000 km.

### 2.5.0 - 30 November 2026

The Battery page has a new Range by charge graph: the app's and the car's range at every charge level, how far apart they are and where you are now, on SoC % or usable Ah. A new Mode card shows when the battery is in its cold mode, and Power limits moved up under the graph. Range and energy left now follow how much energy each part of the charge really holds, measured on three cars, and the app learns your own car's battery as you drive.

### 2.4.7 - 30 November 2026

Small fixes.

### 2.4.6 - 30 November 2026

New PARKS list on the Battery page's History tab: each time the car stood, how much charge it lost, whether that was a drain or only the gauge settling, and the 12 V battery's own record. A charge with the car switched off is kept for up to a week and finished when you next switch it on, and a finished charge now shows as your last charge, not as one under way. My Honda commands are never sent twice, and a fault scan no longer stops the app when the link drops.

### 2.4.5 - 27 November 2026

A frozen Android Auto dashboard is now caught and redrawn within a few seconds instead of about fifteen. Outside and cabin temperature no longer show a false value while the car wakes up, the battery shows as heating only while its heater draws power, and the 12 V discharge over the last park is named for what it measures.

### 2.4.4 - 26 November 2026

The Android Auto dashboard now notices when it stops updating and redraws itself. A horizontal bar can fill its tile instead of staying slim, and a graph tile's number can be turned off, so a tile can be the bar alone. Drive energy can hide its names, numbers or unit, put the names beside the numbers, turn its strip off or fill the tile with it, take its own colours, and fit one row. Steps graphs draw in the colour the designer shows.

### 2.4.3 - 26 November 2026

On a cold day the Battery page explains why BMS usable capacity reads low: a cold battery lowers it, and that is not wear. The cell resistance history compares days of a like temperature in winter, so a colder day no longer looks like a worn battery. If your adapter cannot read the battery's long replies, the app now says so under the top bar and names adapters that can.

### 2.4.2 - 26 November 2026

The Android Auto dashboard keeps updating when it starts with the phone locked. The hill split, Stages and the GRADE tile now read the road's grade from the car itself, no phone barometer or GPS needed. Tiles with a vertical bar can be one cell wide. Groups get their own colours, and a Row fits up to six readings. Graphs can have their own colour, Steps included. Bars keep one thickness on tall tiles.

### 2.4.1 - 24 November 2026

New REGEN % tile: how much of the motor's regen you use, turning teal with a brake icon when the friction brakes take over. Graphs now glide smoothly at the pace their readings arrive instead of jumping. One-row tiles can show just a graph, or a bar beside the number. Raw logs also keep the phone's speed, distance and road grade, never where you are.

### 2.4.0 - 24 November 2026

New Group tile: several readings in one card, as a grid, a row or a label/value table, each as text or a small graph. Tiles can now be one row high, on one line or with the label on the left, and the car screen scrolls when they don't all fit. Every tile's Text tab now works: hide the label, put the unit by the label or the number, pick the layout. The Drive log shows what heating a cold pack took on each drive. The min/avg/max line follows its switch again.

### 2.3.2 - 24 November 2026

A charge continued after the car went quiet stays whole and ends when you unplug. An AC charge that ended while the car slept is saved on its own. Edit a saved charge's end SoC and the charger's energy; loss follows. Typed charge figures survive switching apps, and LOSS shows 0 instead of vanishing. No false cell warnings after DC charges, parked loss ignores the gauge settling, a charge's L/R share covers all of it, and plugging in no longer splits the route.

### 2.3.1 - 20 November 2026

ALTITUDE now shows the height above sea level on Android 13 and older too, where it read about 40-45 m high.

### 2.3.0 - 19 November 2026

USING can now show the car's own instant consumption, the figure its dashboard gauge shows, or power over speed right now, and a wide USING tile shows both with the trip and since-charge figures. The power bar has a new Stages colour in the tile designer that paints it by what you are doing: teal braking, green regen, then by the accelerator from eco to hard. The power bar can also sit below the number, stand upright beside it or fill the tile.

### 2.2.1 - 18 November 2026

The TPMS page now learns and watches your tyres while Android Auto shows the dashboard or the phone is in a pocket, not only with the page open on the phone. Once you have entered the pressures, it reads the wheel speeds in the background above 30 km/h; learning takes about ten minutes of steady driving that way, or two with the page open.

### 2.2.0 - 18 November 2026

When the app was off for a whole charge, from before the cable went in until after it came out, it now notices the rise in charge the next time it reads the car and offers to save it: a "Charge not recorded" card on the Charging page and a notification, with the energy estimated from the charge gained and, if you know them, when it started and finished, AC or DC and the charger's peak and energy. Drivetrain, coolant, 12 V and power use tiles now set the size and weight of their row names and figures in place of the row size; larger sizes pack the rows tighter on short tiles, 12V SOC in columns follows them too, and its graph bar no longer touches the names. The tile designer's preview now shows the tile at exactly the size it gets on the dashboard. Altitude shows height above sea level, as maps do; Settings can switch back to the GPS's own ellipsoid height. Reversing into a space no longer logs "Power limited". Battery current adds both halves of the pack. Vehicle information lists four more modules, among them the front camera. Shared raw logs read correctly on phones set to a decimal comma and carry their date, app version and events.

### 2.1.0 - 15 November 2026

New dashboard tiles: COOLANT (the battery loop, with the drive unit's coolant, fan and pump on a larger tile), TEMPERATURES (six temperatures in one strip) and 12V SOC (the 12 V battery sensor's charge, temperature, current and voltage, as rows or columns), plus twelve figures that were only inside widgets, such as regen power, radiator fan, energy used this drive, magnet and gear oil temperature. One list, grouped by topic, adds a tile or changes one from the tile designer; the power bar, kW readout, load, drive graph and next speed are now value tiles with their drawing. Graphs can sit above, below, left or right of the value or replace it, in plain, stepped or colour-scale bars, and the unit can go beside, under, at the bottom or be hidden. Drivetrain, coolant, 12 V and power use tiles take the label, size, colours and limits, with their own row size and weight. Range gets a range curve and a range bar. The 12 V tab shows the car's own battery sensor, Battery health the capacities the BMS has stored, Vehicle information lifetime counts, fault codes every module, and a DC charge the energy from the station and the loss. The app connects at once after parking and notices a sleeping car wake sooner. The Single Pedal tile is removed for now.

### 2.0.3 - 14 November 2026

Settings has a minimum row height for the dashboard, one for portrait and one for landscape. Rows are no longer squeezed below it: a longer layout scrolls, with whole rows filling the screen. At 100 % six tile rows fit in portrait and three in landscape, whatever the column count; lower values fit more rows, higher ones make them taller. On the Tyres page the chip now reads "Brake fluid level OK", because the car reports only the level.

### 2.0.2 - 13 November 2026

Back in the car after a long park, the app connects at once, and a tap on "Adapter out of reach" tries again. Theme has a slider for the width of the tile border, from 0 to 6. Every page now starts at the top of the screen, with its title at the same height on each. On the regen and brakes tile, the size slider changes the figures only; the lamp names keep their size. The app's version is at the bottom of Settings again.

### 2.0.1 - 13 November 2026

Unlocking the car no longer saves a few-second drive before the real one. Vehicle information has two tabs, Car and Modules: the service schedule and the speedometer are tables again, and Read and Export sit at the top. The regen and brakes tile can now be set in the tile designer: text size, weight, which text shows, each lamp's colour and where it lights. The tile designer has Cancel and Done, and Cancel puts the tile back as it was.

### 2.0.0 - 12 November 2026

A new look: bottom navigation and redesigned Battery health (12 V tab, both battery lines), Charging, TPMS, Settings and Drive log, which exports My Honda+ trips. Design each tile's size, label, colours, limits and graphs; share your dashboard. New tiles for power use, regen and brakes, Single Pedal and drivetrain temperature; Cost of speed is gone. Optional My Honda page: Honda's cloud data, trips and paid remote commands. Fault codes, a maintenance minder, steadier readings and reconnects.

### 1.9.0 - 7 November 2026

More Bluetooth adapters connect. Picking an adapter now also finds classic Bluetooth adapters that were never paired, such as the OBDLink MX+, MX and LX and vLinker BM, lists adapters above your other Bluetooth devices and pairs them for you. Adapters that refuse the usual connection are tried other ways, and an unknown BLE adapter is tested until it answers. A reading cut off mid-request can no longer show up as the next reading's value.

### 1.8.0 - 5 November 2026

Power tiles, the kW readout and Drive energy can show white numbers instead of colours: set it in the tile editor. Clearer tile names, such as CHARGER TEMP, WEAK CELL, DRAW LIMIT and ENERGY LEFT, and long names shrink to fit. The drive graph counts only driving time and holds the last 10 to 60 minutes, squeezing or cutting older driving. Vehicle information reads every module and exports an anonymised copy. MAINS shows a dash with nothing plugged in. The help now matches the screens.

### 1.7.1 - 4 November 2026

Six new tiles: cabin temperature, motor torque in N·m, the highest cell resistance, HV insulation, mains voltage at the charging inlet and the charging station's current limit.

### 1.7.0 - 4 November 2026

New tiles show the power the battery will give and take back right now, so you can see why regen is weak when it is cold or full. The Battery page has an AH view with each cell's capacity. Logs now record power and regen available, cell and insulation resistance, DC/DC temperature, the charging station's current limit and motor torque in N·m. The app notices more reliably when the car is switched off. Drive energy shows dashes until it has counted. A 100-120 V socket charge shows as AC.

### 1.6.1 - 3 November 2026

Fixed the app freezing when you disconnect or switch the car off, which could leave that drive's logs on the phone instead of in your folder. Logs left behind are now moved within a couple of minutes, and empty log files left by earlier freezes are cleaned up.

### 1.6.0 - 3 November 2026

Range, energy left and kWh to full now use what your battery really holds: the usable window shrinks with battery health, and a percent near empty holds less than one near full, so range reads lower and is right when it matters. The power gauge spends more of its arc on everyday driving, up to 140 kW and 50 kW of regen. An AC charge on a warm battery no longer shows as DC. Logs now record AC mains voltage, battery coolant temperatures and HV bus voltage.

### 1.5.0 - 31 October 2026

Edit a saved charge with what the charger showed: start, end, session time, energy or average. A charge the app sees late gets its missed start estimated. Estimates follow your pack's health, as do kWh to go, parked loss and ABRP on worn packs. A brief adapter dropout no longer splits a drive. Fixed: wrong SoC with the Battery or Tyres page open, Android 9 to 11 stopping with the screen off, false Car asleep, logs stuck on the phone, logs lost after deleting the Drive folder.

### 1.4.1 - 31 October 2026

A charge that drops out no longer splits into several sessions: the app waits for the car to say it is still charging, then asks whether to continue. The question now also comes as a notification with Continue and New session buttons, so you see it with the app closed. Fixed a crash when continuing a charge while the car was drawing power. A slightly smaller app.

### 1.4.0 - 30 October 2026

See what heating costs: the Power bar can show aux power in purple, with new tiles for climate, 12 V load, battery heat and heating cost in km. The new Drive graph shows power, speed and altitude for the whole drive, and Drive energy splits it into drive, aux and regen. The app now says when the car heats the battery, notes a cold pack when charging and reports charge lost while parked. Fewer false cell warnings in the cold, and a smaller app.

### 1.3.0 - 30 October 2026

New: upload your logs to your own Google Drive. Choose a folder in Settings, File storage, and switch it on; each log is copied to a Honda e logs folder, and the app sees only the files it puts there. A new switch deletes logs over 30 days old from the phone; with Drive on only those already in Drive, and nothing is ever deleted from Drive. The app no longer freezes on a folder with hundreds of logs.

### 1.2.4 - 17 October 2026

On a battery worn past its hidden reserve, energy left and the range estimate now count only what the pack can really give, rather than a new car's 28.5 kWh, so they no longer read high. Battery health is now shown in Ah, the unit the car reports; a new pack holds 100 Ah, so the number itself does not change. Raw reply logs now carry the right time of day even with trip readings off.

### 1.2.3 - 14 October 2026

With the drive log on, the tyres and battery pages no longer pause the other readings, so the log keeps charge, distance and temperatures the whole drive; the cells refresh less often instead. Battery health and the cell charge levels now stay live on every page.

### 1.2.2 - 8 October 2026

Next speed now shows only what changing speed is worth, worked out on your own consumption. Near empty it no longer promises tens of kilometres for slowing down a little.

### 1.2.1 - 7 October 2026

Tyre estimates now show in 0.05 bar steps, the steps a gauge is set in, with a wider ± that holds the real pressure about 19 times in 20. A tyre whose change is inside its ± shows the pressure you set and reads unchanged, so small wobbles between drives no longer look like one tyre losing air.

### 1.2.0 - 6 October 2026

While charging, see the time and energy left to 80 %, then to 100 %, and plot power against charge level. Tap a saved charge to see its curve; deleting one asks first. The battery page shows health over time from your saved charges. The drive log lists newest first, grouped by month with totals. The default dashboard fits the screen without scrolling. A failed connection now says why, with a fix where there is one, and disconnecting asks first. The car from above has a finer dashboard speaker.

### 1.1.0 - 6 October 2026

The tyres page is rebuilt. Each tyre sits beside its wheel on your car seen from above, in its paint colour. Learning starts at 30 km/h, shows its progress and what it is waiting for, and is kept between drives, so short trips add up; entering the pressures again lets you keep learning or start over. The first estimate comes sooner. A trend under the car shows each tyre drive by drive, so a slow leak stands out. The page stays upright.

### 1.0.2 - 2 October 2026

On supported Android Auto screens, tap a dashboard tile to show it fullscreen and tap again to return to the grid. The Android Auto dashboard stays fixed without scrolling, and the unit button remains available.

### 1.0.1 - 1 October 2026

Shows when the OBD adapter is out of reach instead of an error. Explains background location before asking for it. The connection notification no longer stays after closing the app.

### 1.0.0 - 30 September 2026

Initial app release
