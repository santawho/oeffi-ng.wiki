![Öffi NG Logo](images/ic_oeffi_ng_logo.svg)
This is an enhanced Version of the Android App *Öffi -- King of the Time-table djungle*
(see <https://oeffi.schildbach.de/> and <https://gitlab.com/oeffi/oeffi>) by Andreas Schildbach, with
the changes listed below.

## Discussions

There is a public Matrix group at https://matrix.to/#/#oeffi-ng:matrix.org .
And of course, you may add issues on the Github repository.

## Disclaimer

The current state of the project is "_continuous beta_". That means:
be prepared for unexpected results and behaviour, and frequent updates.

I did the modifications compared to the **original _Öffi_ app** for my own personal use.
They are based on my own personal requirements when using public transport services.
Other users may have other requirements I may not be aware of.
Furthermore, my time to make this app is still limited mostly to periods of bad weather.
Times of good weather are usually reserved to "field testing" the app.
That said, all additional features and user interface design are highly opinionated.
You are free to stay with the **original _Öffi_ app**, if this version does not fit your needs.

Until further decision, this app version **will not be published in any store**
like the _Google Play Store_ or _F-Droid_.

## Download, Install, Update

An easy way to download, install and periodically update _Öffi NG_
is using [Obtainium (get it here)](https://obtainium.imranr.dev/). Obtainium is similar to an alternative app store.
Alternatively, if you do not want to install and trust Obtainium, you can download Öffi NG manually
and then let the app itself periodically check for updates and guide you through the updating process.

[![Get it on Obtainium](https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22de.santawho.oeffi_ng%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fsantawho%2Foeffi-ng%22%2C%22author%22%3A%22santawho%22%2C%22name%22%3A%22Oeffi%20NG%22%2C%22preferredApkIndex%22%3A0%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Afalse%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22filterReleaseTitlesByRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22filterReleaseNotesByRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22verifyLatestTag%5C%22%3Afalse%2C%5C%22sortMethodChoice%5C%22%3A%5C%22date%5C%22%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Afalse%2C%5C%22releaseTitleAsVersion%5C%22%3Afalse%2C%5C%22trackOnly%5C%22%3Afalse%2C%5C%22versionExtractionRegEx%5C%22%3A%5C%22v(.*)%5C%22%2C%5C%22matchGroupToUse%5C%22%3A%5C%22%241-ng%5C%22%2C%5C%22versionDetection%5C%22%3Afalse%2C%5C%22releaseDateAsVersion%5C%22%3Afalse%2C%5C%22useVersionCodeAsOSVersion%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22invertAPKFilter%5C%22%3Afalse%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%2C%5C%22appName%5C%22%3A%5C%22%5C%22%2C%5C%22appAuthor%5C%22%3A%5C%22%5C%22%2C%5C%22shizukuPretendToBeGooglePlay%5C%22%3Afalse%2C%5C%22allowInsecure%5C%22%3Afalse%2C%5C%22exemptFromBackgroundUpdates%5C%22%3Afalse%2C%5C%22skipUpdateNotifications%5C%22%3Afalse%2C%5C%22about%5C%22%3A%5C%22%5C%22%2C%5C%22refreshBeforeDownload%5C%22%3Afalse%7D%22%2C%22overrideSource%22%3A%22GitHub%22%7D)

### Installing for the first time

1. Open this page on your mobile phone.
2. Download the APK file by [clicking on this link](https://github.com/santawho/oeffi-ng/releases/latest/download/oeffi-ng.apk).
3. Open the downloaded file in order to install it for the first time. Follow the prompts and accept the risk.

### Updating

1. Start the app. If a new version is available, you will be asked to download and install the updated APK file.
2. The app can update itself, but requires permission to do so.
   If you accept this, click "download and install" to proceed. Follow the prompts and accept the risk.
3. If you don't trust the app, click "download for manual installation" to proceed with the download by your web browser.
   Then open the downloaded file in order to run the update. Follow the prompts and accept the risk.

## Changes compared to Öffi

Changes in this App as compared to <https://oeffi.schildbach.de/changelog.html>

- Additional provider "Deutsche Bahn (Web)" mapped as new "Deutsche Bahn" provider. It uses a
  different Web-API than the current (Jan 2025) from the original app, which is still available as "
  Deutsche Bahn (2)"
- Both Deutsche Bahn providers are available in "Regional" flavors. They differ by the preselected
  means of transportation. The regional variants de-select long-distance trains by default. This is
  useful for users of the Deutschland-Ticket.
- The provider "Deutschland-Ticket" is now the default. Being an alias, it essentially is the DB
  Regional provider.
- HAFAS based providers show additional texts when available (somehow this did not work correctly).
- HAFAS based providers can now make use of the line colors as delivered by the network provider.
- add bicycle carriage option on HAFAS based providers
- All additional information will be shown now.
- Additional information will be shown in the language of the user-interface, if available,
  otherwise will fall back to English.
- Hyper-links in additional information are clickable and open the web browser.
- URLs in additional information are clickable and open the web browser.
- Phone numbers in additional information are clickable and open the phone app.
- The additional information is shown collapsed by default, but can be clicked to open them.
- Station menu with additional function to open an informational page about the station, if provided
  by the network.
- New product type "replacement service" (train replaced by bus), shown with unique color.
  Right now implemented by DB providers only. 
- New product type "coach".
  Right now implemented by Transitous provider only.
- By clicking on a line number in trip details or station departure views, the complete run of the
  train (tram, bus, etc.) is shown including all stops, if the provider supports this.
  This function is based on an extension of the Public-Transport-Enabler library.
  This is currently implemented for these providers: Non-Legacy-HAFAS-based, DB providers,
  and EFA-based providers (requires more testing).
- The Public-Transport-Enabler library has a new function to load a previously found trip again
  with updated real-time data. This is used by Öffi when opening a stored trip from the query history,
  thereby refreshing its data. This is currently implemented for these providers:
  Non-Legacy-HAFAS-based, DB providers.
- The reload button in the trip overview display is now functional.
- Wherever there is a reload button, you can now also use the swipe to refresh gesture. 
- The preferences in the "direction" section now feature an additional checkmark for
  traveling with a bicycle. This will show additional information, useful if you want to
  carry a bicycle on public transport.
- There is a new setting to disable the use of network specific line colors.
- The preferences in the "direction" section now feature an additional setting for
  the maximum walk distance.
- The trip overview additionally shows relative (remaining) times und platform information for the
  initial legs.
- The trip overview shows an additional blue time line, when searching with a different time other
  than the current time. The time labels have moved to the right when appropriate in order to not
  overlap with the route bars.
- The trip overview shows the duration for each trip at the top.
- The trip overview shows the (lowest available) fare price for each trip at the top.
- The trip overview shows an indicator for each trip at the top, whether all public transport legs
  either are wheelchair accessible or permit bicycle carriage. These indicators are only shown when
  the respective mode of traveling is configured in the preferences.
- The trip details view shows the duration for each public transportation leg.
- The trip details view shows indicators for each public transport leg, whether they are
  wheelchair accessible or permit bicycle carriage. These indicators are only shown when
  the respective mode of traveling is configured in the preferences.
- The trip details view now includes a textual evaluation for each transfer, e.g. with remaining
  time etc. There also is information about when the transfer is on the same platform.
  The walk icons reflect the required "speed".
- The trip details view uses different background colors in order to distinguish public transport
  and transfer sections and the current section.
- The trip details view shows the remaining time of the current section.
- By clicking on the remaining time of the current section, the next navigation instruction is show
  in large letters (even readable by the half-blinds).
- The sections of a trip in the details view are rendered with different background colors.
- The track information in trip details is highlighted when changed.
- Tapping the map icon on transfers to a different station now opens the internal map immediately
  focussing on the relevant area. The context menu may still be opened by long tapping to open
  the external or internal map.
- The trip details view shows names of towns and villages when a bus iterates different localities.
- The pearl line in the trip details view highlights the current location.
- The via station is saved in the query history.
- Entries from the query history can be removed or marked as favorite by swiping left or right.
- When removing all entries from the query history the user can decide, whether really all
  or only non-favorized entries shall be removed.
- The context menu of the stations in the trip details view has a new item "connection via here".
- The list of fares in the trip details view can be toggled on and off.
- VRS provider: fix incorrect walking times.
- Product filters are now saved on a by-provider basis and consistently used in trip search, nearby
  stations and station departures.
- new direction search option for direct/no-changeover connections
- You can now add launcher shortcuts not only for connections from the current location, but also to
  open a list of departures at the station.
- Additional entry in main menu to directly open the station favorites in order to show the
  departures for a single station.
- Switching from nearby stations to favorite stations does not any longer require to open a menu
  with only one item.
- The search function in the nearby stations view has changed: it is now a local filter, where you
  can not only search for stations names, but for line number (e.g. "U1"), too.
- You can define the center of the nearby stations view by searching for a station or address
  or by choosing a point on the map.
- The station names on the departure boards are not truncated any longer, when they do not fit
  into their respective view field. Instead, they are continued on further lines.
- This version now shows the platforms on the departure boards.
- Within the favorite station selection dialog it is now possible to add a new favorite by searching
  for it by name.
- It is now also possible to add an address as favorite.
- You can assign names to the favorite stations. The new name can be used when searching for stations.
- The station departure view now comes with "load later" and "load earlier" buttons to show more
  departures in the future or past.
- The station departure view now shows canceled departures as striked through. These departures
  can be hidden from the view via a toggle button.
- The station departure view now makes the equivalent stations selectable.
- You can change from the station departure view to the nearby departures using the new "radar" button,
  thus showing departures in the neighborhood of the station, too.
- When opening the station departure view from the trip details view, it now shows departures after
  the arrival time, instead of the time of the request ("now").
- The station departure view now shows place names of destinations which are outside the stations place.
- It is now possible to show arrivals at a station.
- The trip details view additionally provides a menu item to show nearby departures.
- When searching for stations or locations, Öffi now offers options to filerthe results for stations,
  addresses or POIs. Caveat: this must be supported by the network provider.
- New function: Quick Location Selector:
    - When searching for connections there is a new function to select origin and destination (and maybe via) even quicker.
    - The function can be enabled in the user interface preferences.
    - The input element shows the most recently used stations. 
    - By dragging from origin to destination, the locations are selected and the connection search triggered.
- New function: Determination of alternative connections:
    - In the overview of the found connections, there is a new "Search Plus" button, if supported by
      the network provider. The button can be used if it is visible and not gray. Each click carries
      out a further search for connections. If the button is active again after that, a further
      search level can be triggered.
    - Additional connections are searched for in each search stage. Newly found connections are
      highlighted with a color to distinguish them. Those suggested by the network are highlighted
      in red, previous and later connections in gray.
    - In the first stages, connections with alternative feeders to the first transfer are sought.
      This way you search for connections where you arrive at the same time but leave earlier. This
      shifts the waiting time from the starting station to the first transfer, thereby making the
      connection easier to reach. These connections are highlighted in green.
    - In further stages, connections with longer transfer times (currently up to a maximum of 30
      minutes) are sought. This means that new, previously invisible connection variants are found.
      These connections are highlighted in blue.
    - Further improvements to the algorithm may be added in the future.
- New application function "Navigator":
    - a connection can be used for navigation, which is started by a new button in the trip details
      view.
    - multiple connections can be navigated simultaneously using multiple "windows", which can be
      switched using the Android task switcher.
    - The navigator is like the trip details view, but is shown with a red action bar, and it is
      interactive.
    - The navigator view has a refresh button, which loads new data for each of the sections of the
      trip.
    - Furthermore, the trip data is refreshed automatically. The update frequency depends on the
      timely proximity of the next action, thus capturing short term changes, e.g. tracks, when
      approaching a change-over.
    - There is a new menu entry "Alternative Connections from here" in the menu at the names of each
      station passed along the route. This opens a new trip search from this station with the
      estimated arrival time at the station. Usually the train already planned will be found and
      suggested again. It is marked by a red frame. You can now browse the new suggestions and
      eventually start a new navigation on the alternative route. Then there will be 2 active
      navigator windows und you can close the one for the route you will not travel any longer.
    - The navigator is also shown on the lock screen, then automatically showing the next navigation
      instruction. While being shown on the lock screen, a long tap will shut off the display again.
      This however requires to enable the accessibility service in the settings.  
    - In order to terminate the navigator click the clear button (cross icon).
    - A permanent notification is created besides the navigation window.
        - It will be updated with new information from the timetable provider.
        - The look resembles the one of the next event display of the navigation window.
        - A sound signal is played whenever there is a change of the estimated time or departure
          track, as well as 6 und 2 minutes prior to the next event. The sound can be changed in the
          Android settings.
    - The log of recent navigation events is shown on a separate page besides the itinerary and the
      next action. You can switch to the other pages by swipen right of left.
    - The next navigation instruction can be output using text-to-speech. You can set up whether
      this should be done never, always, or only when headphones are connected (in order to not disturb
      fellow travelers).
    - The volume may be amplified (configurable in settings) when playing over the media channel.
    - You can optionally activate travel alarms, where you can set the number of minutes
      the alarm will be fired in advance of the departure or arrival at each station.
      Additionally, default times can be set and even for each particular station at the start or a journey.
      These defaults will automatically activate the alarm on future journeys.
    - It is possible to issue event notifications. This function was foremost created, in order
      to output navigation instructions on smartwatches.
    - more functions to come in the future.
- The trip details view has a new function to share the itinerary including a link,
  that can be used by the recipient to load an open the journey in Öffi-NG.
- You can share a trip from the original provider's app to Öffi by using the
  social sharing function of that app.
  Right now, this works with Deutsche Bahn using their app "DB Navigator".
- The handling of the app icons has been modernized:
    - Just the icon of the trip search function is shown in the launcher.
      The existence of 3 icons had confused many users, because this concept of Android is not well known.
    - The icon of the trip search function is now the app icon. This app icon has shortcuts,
    - which can be shown by long holding the icon, and which start the other two main functions.
    - The previous icons can be created from within the app. This function can be found in the preferences menu.
    - The app now uses adaptive icons instead of the legacy ones. Additionally, there are monochrome icons,
      which are used by the Pixel launcher to show themed icons.
- Using a location from map applications like Locus (using the share function) is now working (again).
  Furthermore, sharing a location from Google Maps is now possible, too.
- It is now possible to show maps in portrait mode, too.
  There is a new button in the action bar to toggle the map on or off.
  There is a new button in the map to close it.
- You can adapt the pixel resolution for map views in the settings, thereby showing more or less details,
  while simultaneously changing the font size inside the map.
- Journey routes can be shown in external map apps.
  There are items in the sharing menu on the trip details view,
  where GPX or KML may be chosen as the interchange format.
- When enabling location tracking in the trip details view, the times will be calculated from
  the current position and the current time and shown in magenta color, additionally to the
  times from the network provider. The times are shown on two lines by default, but may be
  shown in compact form on one line, if the times are not significantly different from those
  from the network, and provided that this function has been enabled in the settings.
- When enabling location tracking in the trip details view, the remaining time and distance
  are shown for each future arrival.
- Tapping the time of a stop row in the trip details view shows all available time information
  details.
- By clicking on the "H"-Symbol of the departure or arrival station, you can use the address of
  the station for the connection search. This way, the search is not bound to that station but
  may also include a foot walk to another station.
- When switching the network provider, the locations are taken over (as address) to enable searching
  for the same connection using the other provider.
- New application function: Alternate location search
    - you can now use an alternate provider for searching for locations
    - the location inputs on the connection search screen provide a menu item,
      which switches the search to the alternate provider for the next search operation.
    - However, it is not possible to search for stations, just addresses.
    - There is a new class hierarchy in Public Transport Enabler (PTE)
    - As a first provider, Nominatim has been implemented
- The time input and the "Go" button are now shown above the location inputs, which
  can be changed in the settings.
- Improvements of the date and time input:
  - date and time picker dialogs do not require to tap Ok anymore
  - when time and date are required by the selected mode, the app automatically shows the picker dialogs
  - long tapping the button for selecting the time input mode toggles between "now" and
    "depart at ..." and automatically asks for the time
- The location inputs show buttons to select the current location, choose from contacts and favorites,
  and activate the alternate search function.
- Contact addresses are now resolved on all network providers.
- Location suggestions are now taken from the favorites, too.
- Network providers can now be marked as favorites.
- When choosing a new network provider, the list can be filtered search text
- Network plans can now be marked as favorites.
- Network plans can be loaded as PDFs.
  This removes the requirement to convert them into PNG format first.
- The splash screen was added explicitly, thereby showing it also e.g. on MIUI devices on Android 12. 
- New application function: Voice Commands
    - Available, wenn activated in settings, and speech recognition must be installed on the device.
    - When opening the main menu, the device listens for speech input.
    - When one of the defined command formats is detected, the command will be executed. Provided commands are as follows.
    - Directions:
      - "(TIME) from Hamburg to Berlin Spandau"
      - "(TIME) from Hamburg via Hannover to Berlin Spandau" or "(TIME) from Hamburg to Berlin Spandau via Hannover"
    - Departures:
      - "(TIME) departures at Köln Hauptbahnhof"
    - "(TIME)" is an optional time specification:
      - examples: "at 12 o'clock", "at twelve thirteen", "in one minute", "in ten minutes", "in one hour", "in two hours"
    - _Note: English speech recognition needs further testing by willing beta-testers_
- Timezone support:
    - Öffi now handles timestamps treating timezone information if applicable.
    - Within preferences you can choose:
        - System: all timestamps are shown in the timezone, which has been set on the device by the user.
          This corresponds to the old behaviour of Öffi.
        - Network: timestamps coming from the network or being related to it, especially transit events,
          will be shown in the timezone of the network provider.
        - Location: timestamps, which have been delivered by the network and include specific timezone information,
          will be shown with that.
          This is especially useful for journeys crossing timezone boundaries.
          This is the new default behavior.
    - In order to utilize location-based timestamps, this must be supported by the network provider.
        - Providers based on DB-Web (eg. Deutschlandticket), do not support this.
          There will be unexpected effects for journeys crossing timezone boundaries.
        - International journeys are supported by the provider "Deutsche Bahn International".
- New application function: bookmarked trips
    - Trips can be bookmarked from the trip details view.
    - Navigated trips are bookmarked automatically.
    - Bookmarked trips are show on the directions search page.
    - Bookmarked trips get deleted after a configurable time.
    - The legacy function of last visited trip is not shown by default.
      May be enabled by preference option, and is still available on context menu.
- New application function: Drivers' Mode
    - Location tracking will be activated automatically when showing a journey.
    - When showing a journey, the button to start navigation to the journey's destination will be visible.
    - When tapping a stop in the trip details view, it will open the list of departures at this stop.
      The context menu can still be opened by long tapping.
    - when showing GPS-based estimated times, the times are coloured accordingly:
      green=on-time, red=delayed, blue=early
    - operations planning: like directions for passengers, but separate application part
      and optimized for direct connections and specific modes of transportation.
    - operations navigation: driver navigation from stop to stop.
    - Announcements for the upcoming stops, line and destination as information for passengers.
      (The driver's mobile device should be connected to an appropriate loadspeaker)
    - Operation alarms: remind the driver about upcoming operations
    - ... more in the future ...
- New application function: backup of settings
    - The settings of the app can be saved to a file using the backup function.
    - The settings in the backup file can be restored to the app.
- New application function: customization of application resources
    - load a properties file into the app to override pre-defined resource values,
      such as strings, numbers, booleans and colors.
  - see [documentation](https://github.com/santawho/oeffi-ng/wiki/Customization)
- New application function: show nearby services taking the pedestrian access into account
    - In the view of the nearby stops there is a new presentation mode,
      which is activated using the pedestrian icon.
    - This view shows the departures found at the nearby stops grouped by services.
      The departures within each service group are sorted by the time you have to leave
      for the walk from the current search point in order to catch the departure.
    - You may understand this view as the walk-departures from the current search point,
      and thereby see the current search point as a virtual pedestrian station.
- New application function: vehicle information
    - This function is also known as "train formation (or composition)"
    - From the trip details view you can show informationen about the vehicles
      and their stop-points along the platform for the boarding stations.
    - Availability of this function depends on the network provider.
      Right now only for providers based on DB-Web.
- New application function: rate limiting
    - the Public-Transport-Enabler library now has a local rate limiting
      for the amount of requests sent to the information server.
- New application function: network statistics
    - it is now possible to show statistics about the amount of requests sent
      to the information server
    - it will also show the state of the active rate limits
    - the function has to be enabled in the settings
- New network providers:
    - Üstra
    - KVB
    - RMV
    - TPG
    - BLS
    - Rivier
    - SBM
    - Motis-based:
        - Transitous
        - RNV (by directions.nwex.de)
    - Irish Rail
    - search.ch (improved version based on Transportr)
    - Open Journey Planner basiert:
        - Swiss Open Transport Data (requires personal access token)
        - oev-info.ch (Swiss Open Transport Data with site token)
        - BLS
    - ...
- Integration of the connection score from Bahn-Vorhersage (bahnvorhersage.de).
  You can enable the retrieval of additional information in the "Directions" settings.
  For network providers based on Deutsche Bahn (DB) data, this causes connection ratings
  from Bahn-Vorhersage to be loaded when viewing trip details. These are indicated
  by a red background that intensifies as the probability decreases.
- With preview versions like this one, "About Öffi" provides a link to download the latest APK. On
  top of that, other links are adapted as required.
- Many fixes for known problems in existing functions.
- [for developers: additional project setup (updated Gradle etc.) for developing the app using Android Studio]

This version can be installed side-by-side with the original app. You will then have 2 times 3
startup icons. Those from Öffi NG are the ones with the lighter yellow color.