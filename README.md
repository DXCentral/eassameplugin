# EAS / SAME Decoder for SDR#

Studio 1.2.0.0 · SDR# 1922 Beta · Windows / .NET 10 · AnyCPU (x64 tested).

Automatically monitors EAS/SAME headers across the available received IQ band, independently of the station being heard. A tuned-audio compatibility mode remains available. The panel shows the latest encoder ID, reception frequency, recovery confidence and channel coverage. Details and History retain actual recovered text, including damaged or incomplete headers.


## Studio interface in 1.2.0

The decoder now uses the DX Central Studio design: a power button, a clearly visible installed version, a rounded reception card, consistent selectors and matching History, Details, recording-folder and Test Calendar windows. New unread decodes still appear in red until acknowledged. Horizontal/vertical layouts, IQ channel plans, confidence evidence, CSV export and recording links remain available.

Existing settings and reception history use the same preference keys. Decoder, channelization, repeat recovery, calendar matching and recording-link algorithms are unchanged. This release updates presentation; it does not claim stronger weak-signal decoding.

The current `VALIDATION.md` and `VALIDATION.json` describe this UI update: native current/March x64 SDR# checks, original-IQ playback, responsive layouts and real restart persistence. The earlier version sections below describe their historical validation. No new overnight RF or sensitivity study is claimed.

## Install

1. Finish any recordings and close the target SDR# instance.
2. **Updating:** replace the existing `SDRSharp.SAME.dll` wherever it is already installed under Plugins, and copy the included `HtmlAgilityPack.dll` beside it; do not add a second copy of SAME. **Fresh installation:** extract the preview ZIP into the folder containing SDRSharp.exe, preserving its Plugins folder. The standard location is `Plugins/SDRSharp.SAME/SDRSharp.SAME.dll`. Both DLLs are needed.
3. Keep one copy of the plugin DLL in the installation. Keep backups outside its Plugins tree and root folder.
4. Open **Menu → Plugins → Decoders : EAS / SAME Decoder**. The version is displayed in the panel and Details report.

The preview ZIP is for installation and sharing. The source ZIP is for developers. Neither includes SDR#, VDK binaries, receiver connections, personal settings or recordings.

## EAS test calendar (new in 1.1.5)

Open **Test Calendar…** on the compact panel. Choose states/areas (none checked means all), a calendar month and **Selected day**, **Selected month** or **Upcoming**. Bold dates indicate cached published tests; the list shows the area, start, monitoring end, type, source and schedule status. **Display UTC** switches the calendar and list between UTC and the PC's date-specific local time zone. Recording previews always show both. Regional areas remain distinct from statewide tests.

**Refresh Online Schedule** downloads every event currently published in Global Weather & EAS Society's public calendar, including future-month entries when available. It does not scrape only the visible list. Optional **Auto-refresh at startup / daily** checks when SDR# starts and once per 24 hours while it remains open. Automatic checks default off; manual refresh remains available. No login is needed. This downloads calendar data only, not audio, IQ or reception history.

Previously downloaded dates remain cached in SDR#'s settings and survive normal shutdown/restart. Failed downloads keep the cache. Future online entries retained but absent from a later download are labeled **not in latest download**; check their source before using them. The cache keeps up to 10,000 events, retaining the latest dates if it fills. Empty months mean **no published entries cached**, not that no tests will occur. A successful refresh does not prove a month is complete. The site may change its markup, move tests, publish regional exceptions or delay updates; the status field reports download/parser failures.

Louisiana's official 2026–2028 schedule is bundled, with source attribution. Its 35 valid rows are available offline. The August row under 2027 has a mismatched printed year (8/23/2024) and is flagged/excluded. Other states use the online calendar in this first release; the plugin does not infer future statewide schedules from odd/even-month rules or automatically parse every state's PDF. Official Louisiana and online entries with the same area/start are shown once; different published times remain separate for source review.

Select a future test, set minutes **before start** and **after window**, and choose **Schedule IQ Recording…**. IQ Scheduler **1.0.11 or later** must be installed in the same SDR# instance. Its normal editor opens so you can choose/check the recording receiver, center frequency, bandwidth, file format and storage before saving. Cancel creates no job. No receiver is automatically retuned by downloading or viewing the calendar. Ensure plans do not overlap on the same receiver and keep SDR# open. Calendar updates do not silently change saved plans.

When the calendar provides a start/end window, padding applies to that window once. For an official start with no end, the preview explicitly adds a **60-minute relay allowance**, then your after-padding. This allows for delayed relays; it is not a guarantee that every station will air a test then. Older Scheduler versions and installations without Scheduler can still use the calendar.

**Use calendar context for decodes** adds a separate external-context field to Details, History and CSV. Matching uses approximate original reception UTC from a linked IQ recording when known, otherwise live reception time; IQ playback or Live Rewind with unknown original time is explicitly unavailable. It considers published RMT windows plus a five-minute timing margin, compares readable received event/state codes, flags disagreement and keeps overlapping candidates. Projected and retained entries keep their labels. Context is never a verified station identification, never changes received bytes/encoder IDs, and never increases header-recovery confidence or repeat counts. Matching is offline against the cache; it does not send decode data to the calendar website.

### SDR# beta compatibility

Version 1.1.1 removes the dependency on the newer SDRSharp.Radio.RealResampler type. Mono analysis streams use SDR#'s native IQResampler with a zero imaginary input, then retain its real output. This supports the older March 30, 2026 beta as well as the newer tested 1922 beta. All filtering and rate conversion still use SDR#'s native DSP.

Different beta snapshots can display the same 1922 version while exposing different APIs. The plugin checks its required DSP types at startup. If those are unavailable, it stays disabled and shows an explanation instead of starting an incompatible worker. Existing saved preferences are retained.

## Monitoring modes

- **IQ · Auto band** selects the channel plan from the received band's center frequency.
- **IQ · MW 10 kHz** monitors 530 through 1700 kHz on the North American 10 kHz grid.
- **IQ · FM (US/Canada)** monitors 87.9 through 107.9 MHz on the 200 kHz grid.
- **IQ · NOAA Weather** monitors the seven channels from 162.400 through 162.550 MHz.
- **Tuned audio (legacy)** monitors SDR#'s selected station through detector audio; AM/DSB binaural left and right are analyzed separately.

Channels are included when sufficient IQ fits around their centers: at least 6 kHz total for MW, 200 kHz for FM and 16 kHz for NWR. Status shows the channel count and frequency range. Source, band-center and input-bandwidth changes rebuild coverage automatically. Changing the listening VFO, mode or IF bandwidth does not change the independent IQ channel decoders. International 9 kHz MW channels are not monitored.

Channels are watched concurrently, without scanning or retuning the receiver. The plugin shares native SDR# frequency translation and filtered decimation across channels, then independently resamples and decodes them. Your listening DSB, binaural, CCC and audio-processing preferences remain available. The IQ path precedes those listening processors. Tuned audio remains useful when the listening chain produces a better decode.

IQ monitoring requires a complex source. A spectrum display alone does not supply all the IQ shown: with SpyServer, select a sufficiently wide IQ stream, using Full IQ when appropriate. Channels absent from a narrow stream or recording cannot be monitored. FM requires substantially more IQ bandwidth per channel than MW or NWR.

## Recovery and partial results

MW IQ uses independent upper-sideband, lower-sideband and envelope-AM paths. The sideband paths filter around SAME modulation before tone correlation. One path can succeed when another is impaired. FM and NWR use independent channel filtering and FM demodulation before SAME tone analysis.

The decoder searches multiple timing/byte alignments and tolerates acquisition-preamble errors. A correctly structured short SAME prefix can be retained as Partial even when the remaining fields are missing. Raw damaged text and hexadecimal bytes remain available. Large symbol-clock errors and severe fading can still prevent acquisition.

Version 1.1.2 recognizes the ending of a damaged header from its trailer structure without accepting it as complete. This prevents continuing background audio or the following burst from being appended to that header. The captured payload bytes remain unchanged.

It can also recover a separately labeled header by bit-by-bit majority voting across three damaged physical bursts. It requires compatible frame lengths, plausible burst spacing, strong agreement, valid message structure and recognized originator/event/state codes. Disagreeing complete paths block combining. At most two one-bit errors in structural separators may use a literal `-` or `+` actually present at that position in an original burst. Payload digits, letters and encoder IDs are never filled from grammar. Such selections are counted in Details. A combined header is **unconfirmed**: correlated errors can survive voting, and SAME has no CRC. It is never counted as an extra burst or described as three matching complete headers. No station list, expected date or guessed characters are used.

An identical encoder ID or recognized event found in multiple partial headers can also be shown with its observation count, even when the remaining message cannot be recovered. Character voting can also recover a possible encoder ID independently of the remaining message: every reported ID character must match the same received character in at least two separate bursts. This is labeled Partial · ID combined, and an unreadable duration, location or timestamp is left unresolved. These remain partial results. The encoder ID may describe a relay; it does not establish the identity or location of the received transmitter.

Different paths observing the same physical burst count once. Disagreeing complete path decodes are flagged and excluded from matching-repeat counts. Matching headers on neighboring channels are marked as possible shared audio or bleed-through; they do not establish separate transmitters.

| Rating | Evidence |
|---|---|
| Very high | Three identical, complete physical header bursts |
| High | Two identical, complete physical header bursts |
| Unconfirmed | One complete header without a matching complete repeat |
| Conflicting | Complete headers or paths disagree; variants are retained |
| Repeat-combined · unconfirmed | A valid-looking header recovered by guarded bit voting across three damaged bursts; not independently verified |
| Partial · ID repeated | An identical encoder ID found in multiple partial observations; the rest of the message remains incomplete |
| Partial · ID combined | Each encoder-ID character is supported by matching characters in at least two of three aligned bursts; the rest of the header remains incomplete |
| Partial | Recovered fragments without an accepted complete or combined header |
| End marker only | Ending markers without a usable opening header |

Uncertain IDs appear as **Possible KCMO AM (Unconfirmed)**, for example. The separate recovery rating and Details explain whether the evidence is a partial fragment, repeated ID, combined header or a complete header without confirmation.

These labels describe recovery evidence, not calibrated probabilities or station identification. SAME has no CRC. Encoder IDs may describe a relayed message. Coverage codes describe the affected area rather than the transmitter location.

## Notifications and history

The EAS toolbar button shows the monitored channel count or new-reception count and frequency, so notifications remain visible while the docked panel is behind another tab. Click it to open History. Opening History acknowledges the new count. There is no sound or automatic retuning.

**New in 1.1.4:** the docked station/information field has a red background, white text and a **NEW** marker when the latest reception is unread. This applies to complete and partial results, including tests; red means new information, not alert severity or decode certainty. Opening **Details** acknowledges that latest reception without clearing other unread receptions. Opening **History** (from the panel or toolbar) acknowledges the pending count. Normal theme colors return after acknowledgement, and the next new reception re-arms the highlight. Horizontal and vertical layouts use the same behavior. A restored history alone does not generate new notifications.

Details shows recovered bursts, recovery paths, decoded fields when available, and confidence evidence. When present, the repeat-combined header appears separately above the unchanged raw bursts. Byte-agreement counts describe the received evidence, not a probability that the message is correct. History retains up to 200 receptions with separate grouping per frequency, including simultaneous alerts. History is saved in SDR#'s per-window settings on normal exit. Older saved entries lack per-burst timestamps and are not retrospectively promoted to combined headers; replay the original IQ from before the preamble to apply the new recovery. Auto, Horizontal and Vertical panel layouts remain selectable.

The Processed UTC column remains approximate PC processing UTC, including during IQ playback. When an IQ link is available, Details and CSV also include the approximate original reception UTC and file position. These are separate from processing time and from the transmitted SAME issue day/time. SAME does not transmit its year.

## Alert-area clues

Details and History show **Estimated alert area**. When no usable encoder ID is available, the ID column falls back to this geographic clue. County/parish names come from NOAA's bundled SAME location table, so offline lookup requires no account or internet connection. Full received coverage codes and readable six-digit fields from partial headers are supported. Partial and single-header areas remain explicitly unconfirmed. A damaged code can accidentally name a real county; no missing digits are guessed.

The area describes **where the alert applies**, not the received transmitter's location. Relays can carry distant counties or another encoder's ID. Use these clues alongside your own station lists and audio review.

**Check NWS online** in Details is optional and runs only when clicked. It sends the readable event code and inferred issue-time window to the public NWS API; it does not upload IQ, audio, raw bursts or your history. It searches recent published NWS alerts for an exact SAME event and UTC issue minute. Results show the publishing office, coverage area, source URL and matching evidence separately from received bytes. A single candidate is a possible external match; multiple candidates remain ambiguous. No decoded field or raw header is corrected by this lookup.

NWS's feed normally covers the last seven days and does not contain every relayed/test message. Older IQ recordings, missing or conflicting issue times, unavailable internet, or a message absent from that feed can prevent a match. SAME's missing year is inferred from the linked recording date when available, otherwise the decode's processing date. External matches are clues, not transmitter or message confirmation.

## CSV export

History provides **Export all CSV…** and **Export selected CSV…**. Use Ctrl/Shift to select multiple rows. The export includes processing UTC, frequency in Hz, encoder clue, recovery confidence, event, alert area, optional NWS sources, recording status/path, approximate alert and review offsets, original reception UTC when known, raw bursts and separate scheduled-test context. CSV uses UTF-8 with a BOM for spreadsheet applications and quotes commas, quotes and line breaks. Fields that could be interpreted as spreadsheet formulas receive a protective leading apostrophe; the stored decode is unchanged.

## Linked IQ review

New full-band IQ decodes made during Baseband File Player playback retain the source file and approximate sample position, even when that file's original date cannot be parsed. Existing history with playback processing time alone cannot be safely linked from its wall-clock timestamp; replay those alerts with this version to capture their positions.

During live reception, the plugin can use the current receiver's IQ Scheduler or saved Live Rewind metadata when exposed by those plugins. While Live Rewind is replaying delayed IQ, hook ordering can make the original reception time uncertain; the plugin does not assign a recording by processing time in that situation. Replay saved IQ in Baseband File Player to establish its position. Alternatively, for live decodes open **Recording folders…**, select your IQ / saved-buffer roots, then click **Find recordings**. Dated subfolders are included. With selected rows, only those unlinked decodes are searched; with no selection, all unlinked live decodes are searched. Folder scanning runs in the background only when requested. No recording is created or retained by SAME.

Folder matches require a recognized recording start time, a valid two-channel IQ WAV/RF64 header, an overlapping duration and a captured band containing the decode frequency. Native `SDRSharp_YYYYMMDD_HHMMSSZ_…Hz_…wav` timestamps are UTC. Older dated-folder/local-time filenames use the Clock plugin's saved recording timezone and repeated-DST-hour choice, or the PC timezone if unset. Time/band matches are marked **Possible recording; receiver unverified**. Multiple matching files remain unlinked until you choose one with **Link IQ file…**. No match, unreadable files, and unavailable folders are reported. Recordings without recognizable frequency/time names may require replaying the alert to capture its file position instead of searching.

Select **Baseband File Player** as SDR#'s source, then select a reception and click **Review recording** in History or Details. The plugin opens the linked IQ file if needed, tunes to the alert frequency and seeks approximately five seconds before the alert, clamped to the start of that file. Playback remains paused if it was paused; press SDR# Play to listen. It will not switch a live receiver to File Player. Finish a recording before attempting to open it. Missing/changed files, unsupported player controls, an unfinished native file overview, and out-of-band filter/frequency positions produce a status message instead of a blind seek.

Positions are approximate because of host buffering, decoding/filter delay, and filename timestamp precision. The pre-roll applies within the linked file; it does not load the previous segment. Recording links and completed online results persist with the normal history save when SDR# exits. Moving or deleting a file can break its link. The plugin does not modify IQ files.

Offline county data: [NOAA Weather Radio SAME codes](https://www.weather.gov/source/nwr/SameCode.txt). Optional online service: [NWS API documentation](https://www.weather.gov/documentation/services-web-api). NOAA table snapshot retrieved December 6, 2026; no ownership mapping for encoder labels such as JACEAS2 is bundled.

## Performance and validation

See VALIDATION.json for the exact tested binary, recordings, controlled tests and limitations. Controlled modulation/noise fixtures exercise protocol and channel isolation; they do not establish field weak-signal improvement. Compare recovered bytes on your original IQ recordings.

IQ buffering follows the incoming sample rate. Channels are distributed across up to four workers, depending on available CPU cores and channel count. Status shows the busiest worker's processing time as a percentage of the input duration, not total computer CPU usage. Wideband monitoring uses more CPU and memory than tuned audio. An overflow stops monitoring and reports the failure instead of joining samples across a gap. Reduce source bandwidth or competing DSP load and re-enable if necessary. Source, source-rate, band-center and detected playback-position changes restart synchronization. After seeking, replay from before the header preamble when possible.

The 1.1.0 IQ-path validation recovered WWL with three matching headers, WONE with two matching headers, and WJR with two matching headers plus a flagged path disagreement in the supplied recordings. The 1.1.1 compatibility checks repeat simultaneous MW/FM/NWR and real WWL audio tests on March and newer beta runtimes, plus narrow NWR and wideband performance checks. The 1.1.2 update retains the 1.1.1 tone acquisition, resampling and channelization code. It adds damaged-frame ending detection, guarded repeat recovery and clearer partial-field evidence. In the tested December 6 IQ excerpts, it recovered a combined header ending in KCMO AM on 710 kHz where no individual burst was complete, and a possible KMLB encoder ID on 540 kHz while leaving an unreadable duration unresolved. Some captures permit more recovery than others; the plugin keeps the weaker result partial when the evidence does not support a complete header. These are encoder IDs, not verified transmitter identifications. This is a limited field comparison, not a measured weak-signal success rate. The very weak 960 kHz example remains unresolved; no station has been identified from it.

Version 1.1.3 adds location clues, optional online corroboration, CSV export and recording links. Its decoder, tone-acquisition and repeat-recovery logic are unchanged. Native checks on both tested 1922 snapshots cover offline counties, the damaged JACEAS2 example against live NWS data, CSV formatting, original IQ file-position capture, five-second pre-roll, switching between linked files, ambiguity/missing-file handling and History layout. The real 710 kHz weak-alert recording still produces its separately labeled repeat-combined KCMO header. These tests do not establish a new RF sensitivity improvement. See VALIDATION.json for the exact tested binary and limitations, including live-recorder integration not exercised by these isolated playback checks.

Long unattended live sessions, different computers, every hardware/source combination, and Live Rewind's delayed-IQ ordering need further field testing. Use compatible IQ through SDR#'s Baseband File Player; the plugin does not directly open audio files.

## Build and license

Place the source ZIP's SAME and Shared folders beside lib in Airspy's VDK, prepare its SDR# runtime as directed by the VDK, and build with the .NET 10 SDK using `dotnet build -c Release`. SDK references are compile-time only. Restore the pinned HtmlAgilityPack 1.13.1 dependency from NuGet; its runtime DLL must remain beside the plugin. See THIRD-PARTY-NOTICES.txt and HtmlAgilityPack-LICENSE.txt.

Keep LICENSE.txt with redistribution. The Airspy VDK license and its Airspy ecosystem restriction apply.


## Retained 1.1.4 UI validation

The 1.1.4 Release build completed with zero warnings and errors. A separate native SDR# 1922 instance verified the rendered red/white notification in light and dark themes, horizontal and vertical layouts, partial and complete display cases, acknowledgement through the actual Details and History dialogs, re-arming on a subsequent reception, preservation of other unread counts, and the visible version. Those were UI fixtures, not new RF decode tests. That release left decoder DSP, channelization, repeat recovery, recording links and CSV export unchanged from 1.1.3. The older March beta was not rerun for that UI-only change.

## 1.1.5 validation

The Release build completed with zero warnings/errors. Isolated native SDR# checks cover the actual public UTC calendar download, parsing all distinct captured events, future published dates, preserved history, duplicate removal, official Louisiana times against Central DST rules, damaged-calendar rejection, retained-future-date labeling, separate context/agreement/conflict cases and original IQ-time selection. The real Scheduler editor was exercised for Save, Cancel and duplicate imports, exact padded UTC start/duration and receiving-zone folders. Native restart verifies cache, state filters, UTC preference, automatic refresh preference and saved plans. The calendar was visually checked in SDR#'s actual Light and Dark themes, at full and minimum size. See VALIDATION.json for scope, counts and binary hashes.

Decoder DSP and repeat-recovery code are unchanged from 1.1.4. This is not a new weak-signal decode test, full-state schedule audit, overnight hardware/NAS test or rerun of the older March beta. Calendar-to-job source changes require manual review; automatic receiver-overlap warnings and change notifications are follow-up work. Ensure the chosen receiver has no overlapping plans before saving.
