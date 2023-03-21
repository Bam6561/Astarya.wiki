<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/LucyferBot/wiki"> Home </a></p>

## Commands
| Command | Aliases | Description | Arguments | Examples |
|:--------|:--------|:------------|:----------|:---------|
| Avatar | avatar, pfp | Provides the user's profile picture. By default, the size of the image is 1024x1024. Additional arguments adjust the size of the image in choices of 128, 256, & 512. | [0]Self [1]Mention/UserID/Size [2]Size | avatar, avatar 256, avatar @Bam, avatar 204448598539239424, avatar @Bam 512, avatar 204448598539239424 128 |
| Emote | emote, emoji | Provides the mentioned custom emote as a file. Argument is the requested emote. | [1]Emote | emote :happyFeetDance: |
| Poll | poll, react, vote | Creates a reaction vote with up to 10 options. The options are arguments separated by commas. | [2, ++PollOptions | poll hot pizza, cold pizza |
| Profile | profile, whois, who, user | Provides information about the user. | [0]Self [1]Mention/UserID | profile, profile @Bam, profile 204448598539239424 |
| Remind | remind, alert, timer | Sets a timer and alerts the user when the time expires for up to a day's maximum length. Arguments provide the time duration, type, and event name. The bot recognizes the following data types for 1 argument: (0-86400)s, (0-1440)m, (0-24)h - and for 2+ arguments: hours, hour, hrs, hr, h, minutes, minute, mins, min, m, seconds, second, secs, sec, s. | [1]TimeDuration&TimeType/Time [2]TimeDuration/TimeType/EventName [3++]EventName | remind 30m, remind 1h take out laundry, remind 20 minutes feed the fish |
| Server | server, serverinfo | Provides information on the Discord server. | [0]Server | server |

<p align="right"><a href="#top">Back to Top</a></p>

<p align="center"><a href="https://github.com/Bam6561/LucyferBot/wiki"> Home </a></p>