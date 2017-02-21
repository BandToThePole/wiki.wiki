# Explorer app specification

I've separated these into two separate apps because a) if I'm developing the Norway version in under a week then I want to use tools I'm familiar with (Xcode, Objective-C) and b) the Antarctic version of the app will need to integrate more tightly with Iridium Everywhere, whilst Iridium Go can be used for the Norway version.

## March/Norway version

* Probably written in Objective-C by Thomas due to time constraints
* Mirrors the functionality of the UCL version, whereby James has to trigger data collection twice a day
* During the recording sessions heart rate will be recorded, along with calorie consumption. Distance travelled will be estimated using the Band, GPS data possibly collected from phone
* Not going to immediately focus on battery consumption as the app will not need to be always running
* All data will be stored locally in a SQLite database (I'm familiar with the API here, although I may use a [C++ wrapper around SQLite](https://github.com/thomasdenney/Storm) that I wrote for another project - **license is Apache 2.0, please can somebody check if I'm OK to do this**). Data export will be via JSON file that can be mailed using Apple Mail app or Iridium's mail service. I expect that the app will provide James with the option to set the time period for which he wishes to export (e.g. everything to day, everything between X and Y times, everything for the whole trip)
* I expect that the data export will look something like the following JSON encoding:

```json
{
	// These are almost certainly redundant as they should correspond to the
	// start time of the first recording session and end time of the last recording session
	"period_start": "ISO Time",
	"period_end": "ISO Time",
	// Each recording session corresponds to something that James triggers
	"recording_sessions": [
		{
			"start": "ISO time",
			"end": "ISO time",
			"locations": [
				{ "time": "ISO time", "lat": number, "long": number }
				...
			],
			"heart_rate": [
				{ "time": "ISO time", "bpm": number }
				...
			],
			"calories": [
				{ "time": "ISO time", "total_calories_since_start": number }
				...
			}
			"distance_since_last": number // Might reconsider this
		}
		...
	]
}
```				

## December/Antarctic version

* App will probably be written in Xamarin, although may not need to use cross platform APIs (e.g. Xamarin Forms) because James will be using an iPhone. I need to research how Xamarin exports certain iOS APIs (e.g. Core Bluetooth)
* I imagine data storage will still be in SQLite still; Xamarin has wrapper around this IIRC

**TODO: More detail, I need to understand Iridium Everywhere requirements better before I can pursue more detail here**