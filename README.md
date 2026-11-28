MC & NPC ambient voice subtitles (AmbientVoiceSubtitles 1.1)
===========================================================================

**English** · [简体中文](须知.md)

Floating subtitles above the player character and NPCs for their ambient voice
lines ("barks") in Risen.
The plugin ships no text of its own: it reads the game's own
data\compiled\strings.pak and follows the language selected in the game options,
so a translation patch also shows its text.


WHAT'S NEW IN 1.1
-----------------
- Complete subtitle coverage. 1.0 only captured the voice channel, so dialogue
  the game plays through the sound channel had no subtitles at all; 1.1 also
  hooks the sound playback layer, and those lines now show subtitles.
- Subtitle duration now matches the voice automatically. Three adjustable values
  are new: minimum on-screen time, maximum on-screen time and extra linger time.
  They keep a line from flashing by, from staying too long, and from
  disappearing before the voice ends.
- The Steam public beta branch is supported by the same .asi; the plugin detects
  the game modules and writes which version it found to the log.
- Crashes and hangs are written to a report (AmbientVoiceSubtitles_crash.log,
  with a stack trace), so there is evidence when something goes wrong.
- Quieter logs: DebugLog=0 by default (key lines only, file size kept in check);
  set DebugLog=1 to record every detail when something needs investigating.


REQUIREMENTS
------------
- Risen, Steam version. Tested only on the current default Steam build
  and the public beta branch
  (Steam -> Risen -> Properties -> Betas -> publicbeta). The 2009 original was
  not tested.
- Built on Ultimate ASI Loader: the game's bin folder needs a 64-bit ASI loader
  dll, such as d3d9.dll.
  https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases


INSTALLATION
------------
1. Copy the bin folder from this zip into the game's bin folder, e.g.
   ...\Steam\steamapps\common\Risen\bin
2. Make sure the 64-bit ASI loader dll is there. Start the game. Done.
3. Edit AmbientVoiceSubtitles.ini to change settings. Saved changes apply
   automatically - no restart, no reloading a save.


Result:

    bin\d3d9.dll                       ASI loader (64-bit; can be binkw64.dll/dinput8/
                                       dsound/etc.)
    bin\AmbientVoiceSubtitles.asi      this plugin
    bin\AmbientVoiceSubtitles.ini      config

If AmbientVoiceSubtitles.ini is missing, the plugin writes the default one next
to the .asi on the next launch. An existing .ini is never overwritten.


CONFIGURATION
-------------
All settings live in AmbientVoiceSubtitles.ini; every key has a bilingual
comment.

    Enabled         1 = on, 0 = off (master switch)
    Language        auto = follow the game's voice language (recommended). You
                    can also change to English / German / French / Italian / Spanish
                    / Polish / Russian, or write a column name such as
                    French_Text
    HeightCm        height above the speaker's head, in centimetres
                    (230 = 2.30 m)
    MinDurationMs   minimum time a line stays on screen (ms). 0 = no minimum
    MaxDurationMs   maximum time a line stays on screen (ms). 0 = no cap
    DurationTailMs  extra time after the voice ends (ms)
    FadeMs          fade-out time (ms). 0 = no fade, it just vanishes
    DistanceFade    1 = enable distance fading, 0 = disable this feature
    FadeStartM      distance where fading starts (metres)
    FadeEndM        distance where the text is completely hidden (metres)
    MaxMessages     max lines on screen at once (1-8)
    Color           AARRGGBB; a 6-digit RRGGBB value also works
    DebugLog        0 = key lines only (keeps the file small), 1 = every detail
                    (for troubleshooting)
    ExitCrashLog    1 = write the crash at game exit (for troubleshooting)


CHECKING IT WORKS
-----------------
The plugin writes bin\AmbientVoiceSubtitles.log. After a session, look for:

    === AmbientVoiceSubtitles v61 loaded pid=... ===
    layout: stable              (or publicbeta)
    PAK loaded: N keys, column=English_Text
    selfcheck: ===== N ok, 0 warn, 0 fail =====

v61 is the internal build number; the release is version 1.1. The self-check runs
after the hooks are installed, after the first subtitle is drawn, and after every
ini reload; a fail line just above the summary says what is wrong.

With DebugLog=0 the log keeps only key lines and is trimmed to the newest
1 MB / 5000 lines once it passes 1.2 MB / 6000 lines. With DebugLog=1 every
detail is recorded (hard cap 128 MB).

If the game crashes or hangs, bin\AmbientVoiceSubtitles_crash.log gets a report
(2 MB cap). If there is no log file at all, it means the plugin was never loaded: check
the ASI loader in bin folder.


REPORTING BUGS
--------------
- Nexus Mods, comments / bugs section:
  https://www.nexusmods.com/risen/mods/76
- GitHub issue:
  https://github.com/vimove/Risen-AmbientVoiceSubtitles/issues

If you hit a problem, set DebugLog=1 in the ini, run the game again and do what
triggered it. Please attach bin\AmbientVoiceSubtitles.log and
AmbientVoiceSubtitles_crash.log. The logs are sanitized when written and the
source is public on GitHub, so attaching them does not leak personal
information. Screenshots are welcome too. It also helps to tell us: which game
build you run (Steam default, publicbeta or another), whether a translation
patch is installed and which version, and your OS version and bitness.


KNOWN LIMITATIONS
-----------------
- At most 8 lines on screen at once.
- The speaker is matched as "started talking within the last 1.5 s and is the
  nearest such entity"; two people saying the same line at the same time can
  make the subtitle appear over the other one.
- A few lines have no matching text row in the game data and are skipped
  silently.
- A few lines have a voice/subtitle mismatch. That is not a bug: the original
  game has the same issue.


UNINSTALL
---------
Delete AmbientVoiceSubtitles.asi from bin. You can also delete the matching .ini,
.log and _crash.log if you like.
