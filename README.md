# Tire Data Tracking

**Open the app:** https://themohawk13.github.io/Tire-Data-Tracker/

Code on GitHub: https://github.com/TheMohawk13/Tire-Data-Tracker

Currently on V1.4 Beta

Everything the Tire Set Tracker does (dry and wet allocation, sessions, laps, saved events), plus a **Runs** tab for recording each run's pressures and temperatures, a garage prep section for durometer readings on each tire set, buttons to send a run or a whole session to the engineer, a **History** tab for looking back at past events, and a backup file for keeping your data safe or moving it to another device.

Created by Ryne Hoover Transportation.

This is a separate project from Tire Set Tracker. It has its own repository, its own address and its own saved data, so the two never mix.

## Put it on your phone

1. Open https://themohawk13.github.io/Tire-Data-Tracker/ in Safari (iPhone) or Chrome (Android) and let it finish loading. (The github.com address only shows the code. It does not run the app.)
2. iPhone: tap **Share**, then **Add to Home Screen**. Android: browser menu, then **Install app** or **Add to Home Screen**.

The icon has a blue accent so you can tell it apart from Tire Set Tracker.

## How to use it

**Tire sets tab** works like Tire Set Tracker: create an event, pick a series from the **Series** list, and add your sets. The list starts with Michelin Pilot Standard (5 dry, 3 wet), Michelin Pilot Endurance (7 dry, 5 wet), GT World Challenge America (6 dry, unlimited wet) and Test (no limit), and each entry shows its limits. Laps and the allocation counters come from the runs you record on the Runs tab.

**Track.** Each event has a **Track** box under the event name. Type the track once and it is offered again for your other events; "road america" and "Road America" count as the same track. Events from before V1.3 start with the box blank.

**Your own series.** Choose **+ New series…** at the bottom of the Series list, type a name (for example WeatherTech Championship, Porsche Carrera Cup or Lamborghini Super Trofeo), the **Max dry sets** and the **Max wet sets**, and tap **Save series**. Leave a max blank for no limit. You can also list the series' sessions, separated by commas; leave that blank to use Practice 1, Practice 2, Qualifying and Race. Your series then sits in the list with the built-in ones and shows its counters, "N left" and over-limit warnings the same way. To change one, select it and tap **Edit series**. To remove one, open Edit series and tap **Delete series** twice; events that used it keep their limits. Saved series stay on this device and can be used for any event. The four built-in series can't be edited.

**Several cars at one event.** If you look after more than one car, tap **+ Add car** at the top. Each car gets its own tire sets, its own dry and wet counters and its own runs (run numbers count up per session for each car), while the event name, date, series and session list are shared. Tap a car's name to switch to it; a car with runs out on the track shows how many. Open **Rename or delete this car** to give it a name or number such as "#12", or to delete it (tap twice, and its sets and runs go with it). When an event has more than one car, the messages you send start with the event name and the car, for example "Daytona · #12".

**GT World Challenge America events** allow 6 dry sets and unlimited wet sets. If you are in the bronze test, tick **Bronze test for this car** to allow a 7th dry set. Wet sets have no limit, so the wet counter just counts the sets you have used. The tick is saved with the car.

**Runs tab** follows how a session actually goes:

1. **Send out.** Choose the tire set and the session, enter the cold pressures for LF, RF, LR and RR (optional), and tap **Send out**. If you took them, also enter the **Ambient temp** (for example the garage air temperature when you set the base pressures) and the **Track temp**, and pick the **Conditions** (Clear, Sunny, Mostly sunny, Partly cloudy, Mostly cloudy, Cloudy, Fog, Drizzle, Light rain, Rain, Heavy rain, Thunderstorm or Snow) from the drop-down. All of these are optional, and each is one value per run. The Conditions drop-down is picked by hand and starts empty for every run, so an old choice never carries over. The run appears under **On track** as, for example, "Practice 2 · Run 3". The runs are numbered automatically within each session.
2. **Bring in.** When the car comes in, tap **Bring in** on that run and enter the laps, the hot pressures and the tire temperatures (inside, middle, outer) for all four tires, plus the **Ambient temp**, **Track temp** and **Conditions** if you didn't already enter them at Send out (a value entered here replaces one entered at Send out). Fill in only what you measured. Tap **Save run**.
3. The pressure you set after the engineers' changes goes in as the cold pressure of the next run. When you pick a tire set, the screen shows the last hot pressures recorded on it for reference.

Finished runs are listed under their session as a table with the four tires in columns, including the pressure change and the inside minus outer temperature difference. Under the table, the run's ambient temp, humidity, track temp and conditions show if they were entered.

**Weather fills in ambient temp and humidity for you.** The **Runs** tab (at Send out, and again at Bring in) has **Ambient temp**, **Track temp** and **Humidity %** boxes. When you open the tab, the app asks the phone where it is, finds the weather stations closest to that spot (airports, but also the home, roadside and farm weather stations that report to the National Weather Service), and puts the middle value of the closest five readings in the boxes. The note under the boxes says how many stations it used, how near the closest and farthest were, and how old the oldest reading is. If there are no small stations close by, it uses the nearest airport. Track temp is always yours to type in.

- It needs a signal at the track, and the phone asks once for permission to use your location. Without either, type the numbers in as before.
- It covers US locations only. In the country there is usually a station within a few miles, but in remote places the closest ones can be farther away, and the note tells you how far. The numbers can still be a few degrees off from what you feel at the track.
- The list of stations the app searches is the file `stations.json` in this repo, rebuilt now and then. The nearest-station search happens on the phone, so your location is not sent to anyone; only the station names are asked of the weather service.
- Numbers you type are never replaced. Tap **Get weather** to replace both boxes with a fresh reading.
- The temperature is filled in as °F (the service reports °C and the app converts it). The app has no unit settings, so if your team works in °C, type your own number.

**No units.** The app has no unit labels or unit settings. Type your numbers in whatever your team uses (psi, kPa or bar, °F or °C). Nothing is converted, so what you type is what the engineer sees.

**Pressures keep what you typed and always show a decimal.** Type 27 and it becomes 27.0 when you leave the box. Type 1.80 and it stays 1.80. Tables and messages show the same numbers (27.0, 31.6, 1.80). The pressure change uses as many decimals as the larger of the cold and hot readings, with at least one, so 1.80 to 2.05 gives +0.25 and 27.0 to 31.2 gives +4.2.

**Sending to the engineer.**

- **Send a run.** As soon as you tap **Save run**, a "Run saved" bar appears with a **Send run** button. Every finished run in the list also has its own **Send** button, so you can send it later or send it again.
- **Send a session report.** Each session has a **Send session report** button. It sends every finished run in that session, the laps per tire set, and the garage durometer readings of the sets used.
- **Choose where it goes.** On a phone, the share sheet opens, where you pick WhatsApp, Messages or any other app. If the share sheet isn't available, a window shows the text with **WhatsApp**, **Text message** and **Copy** buttons. You can edit the text there before you send it.
- **From a paper sheet.** Enter the run from the paper, then send it the same way.

The message is plain text, for example:

```
Road America (06/12/2027)
Practice 2, Run 3 - Set D3 (Dry), 8 laps
Cold pressure: LF 27.0 · RF 27.0 · LR 26.0 · RR 26.0
Hot pressure: LF 31.2 · RF 31.6 · LR 29.8 · RR 30.1
Pressure change: LF +4.2 · RF +4.6 · LR +3.8 · RR +4.1
Ambient temp: 68
Track temp: 91
Temp in/mid/out:
LF 188/182/174 (in-out +14)
```

**Durometer (garage prep)** is recorded once per tire set, not per run. On the Tire sets tab, scroll to **Durometer (garage prep)**, choose the set, and enter the inside, middle and outer readings for LF, RF, LR and RR as you prep the tires before first use. Saving again for the same set replaces the earlier readings. The readings show on that set's card.

**Edit sessions.** Under **Start a run**, open **Edit sessions** to add sessions (for example "Practice 5" or "Race 2") or remove ones you don't need. A session that already has runs can't be removed. New events start with a default list that depends on the series (the built-in ones, or the sessions you saved with your own series), and you can change it.

## Export this event to a spreadsheet

At the bottom of the **Runs** tab, **Export this event** makes a spreadsheet of every finished run in the event. There is one block per tire set: the set name, its total laps (including laps from a previous event) and the sessions it was used in, then each run laid out like the tables in the app, with LF, RF, LR and RR in columns. Anything left blank is left out (rows with no readings, Change or In - out when a tire is missing a number, runs and sets with nothing logged). With more than one car, each car's sets are kept together and the car is named.

- **Share spreadsheet file** makes a CSV file (tire-data-EVENT-DATE.csv). On a phone the share sheet opens, so you can send it by email or message, or save it to Files. Where the share sheet is not available the file goes to your downloads. Google Sheets and Excel both open it.
- **Copy for Google Sheets** copies the same thing as text. Open a sheet, tap a cell and paste.

A CSV file has no colors or formatting, so the blocks are separated by blank rows. It reads well but is harder to sort and filter than a flat table. History is the place for comparing across events.

## History: looking back at past events

The **History** tab looks across every event saved on the device and lists the finished runs that match what you pick. You can filter by **Track**, by **Dry** or **Wet** tires, by an **Ambient temp** range and by a **Track temp** range (type a from and a to, or just one of them). Runs with no temperature entered are left out while a temperature filter is on. Each run shows its event, track and date, the set, session and run number, laps, the cold and hot pressures and the change for each tire, the tire temperatures, and the ambient and track temperatures. **Open event** jumps to that run's event on the Runs tab. History only shows what you recorded; it does not calculate averages.

## Backup and moving to another device

At the bottom of the **Tire sets** tab, **Backup and moving devices** has two buttons.

- **Save all my data** makes one file (tire-data-DATE.json) with every event, car, set and run. On a phone the share sheet opens, so you can save it to Files, AirDrop it, or send it by email or message. Where the share sheet is not available the file goes to your downloads.
- **Bring in data** reads one of those files and merges it into what is already on the device. It never replaces your data. New events, sets and runs are added. If the same item was changed on both devices, the most recently changed copy wins (an item is replaced as a whole, so an event renamed on one device and re-dated on the other keeps only the newer of the two). Something you deleted stays deleted unless the file has a copy that was changed after the deletion.

To move from a phone to a tablet, save the file on the phone, then open the tablet's copy of the app and bring that file in. For the cleanest result, set up an event on one device, bring it into the other, and only then log runs on either; two tire sets with the same name created separately on two devices become two sets, the second one shown as, for example, "D1 (2)". Run numbers are worked out from the time each run was sent out, so if both devices log the same session the numbers follow that order.

A phone browser tab can have its data cleared after a few weeks of not being opened, so add the app to your Home Screen (the reminder at the top of the page shows only in a browser tab), and save a backup file now and then.

## Fixing mistakes

- **Discard a run that is still on track:** tap **Discard**, then tap it again to confirm.
- **Remove a finished run:** tap **Remove** next to it, on the Runs tab or on the tire set's card.
- **Delete a set, a car, a series or an event:** tap the delete button, then tap it again to confirm.
- **Skip the opening screen:** tap anywhere on it.

## Where your data lives

Everything is saved on **your own device only**. People you share the link with start with a blank copy. Clearing your browser's website data erases it, and a different phone or browser will not have your events unless you bring in a backup file (see above).

---

© 2026 Ryne Hoover Transportation. All rights reserved. Copying, modifying, redistributing or reselling this code requires written permission.
