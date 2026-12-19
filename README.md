# InkReel

Write on top of YouTube lessons with an Apple Pencil.

Open a lesson (or paste any YouTube link), and the video plays with a clear ink layer on top:

- **Write on the video.** Pressure-sensitive pen, highlighter, eraser, lasso, undo. The video fills the screen; the bars float on top and hide while you write. The Pencil pauses the video. Your palm does nothing: no tap gestures on the video, and the buttons and slider ignore touches while the Pencil is in use or hovering, or right after it.
- **Colours.** 5 saved colours per tool in the toolbar (tap the active one again to change it), a palette that reads on dark videos and white pages, any colour by picker or code, six thicknesses.
- **Scribble to erase.** Like Apple Notes: scribble over ink, then keep the Pencil still for a moment. What will be erased turns red; lift to erase, move to cancel. Lifting without the pause always keeps your ink, so an X or a tick never erases anything.
- **Two fingers on the video.** Tap = play / pause; quick swipe left or right = back or forward 10 s. Silent: the bars stay hidden, only a small mark fades. Both fingers together and quick; ignored while the Pencil is in use or hovering, so a resting palm does nothing. The bars never hide while you hold the slider.
- **Three-finger swipe.** Left undoes, right redoes.
- **Pen delay option.** Off by default (the original pen). Turn on "Lower pen delay" in the menu to draw once per screen frame and slightly ahead of the tip. Pencil hover shows where the tip will land.
- **Keep note.** Saves what you wrote at the moment you started writing. The note comes back on screen when the video reaches that moment, and shows as a marker on the slider.
- **Your files.** Add your own PDFs and videos (MP4, MOV) from the Files app. Write on every PDF page, with blank notes pages; your own videos play without ads, with the same timed notes. Files and notes stay in this browser (IndexedDB); nothing is uploaded.
- **Focus timer.** Pomodoro rounds (25/5 or 50/10, a long break every four), with a chime and the time in the tab title.
- **Progress.** Minutes focused today, day streak, a 7-day chart, notes kept, videos finished, and a countdown to your exam.

Everything you write stays on your device (browser storage). Videos play from YouTube and belong to their creators.

Built as one static page: `index.html`. Served with GitHub Pages.
