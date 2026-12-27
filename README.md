# Astaa for Claude

Astaa is an AI video editor for talking-head videos. This plugin lets you edit a video of one person talking into a vertical Instagram Reel, TikTok or YouTube Short from a chat with Claude, with captions (subtitles), graphics and sound.

Astaa edits the footage you filmed. It does not generate people, voices or video.

## What is inside

- **The Astaa connector** (`https://astaa.io/api/mcp`), which starts reels, shows storyboards and gives you the finished file.
- **One skill, `edit-talking-video`**, which teaches Claude the steps: check that the video fits, agree on a style and its cost, show the storyboard, take your changes, and render only after you say yes.

The plugin has no scripts and no hooks. It runs nothing on your computer.

## Set up

1. Add the plugin, then connect Astaa under Connectors.
2. Sign in with your Astaa account. You can make a free one at https://astaa.io.
3. Put your video on Google Drive, Dropbox or OneDrive, shared so anyone with the link can view it.

## Things to ask

- "Add word-by-word captions to this video of me talking: [link]"
- "Turn this talking-head video into an Instagram Reel with graphics: [link]"
- "Is my storyboard ready? Show it to me."
- "In scene 4, use blue instead of purple."

## Good to know

- One person talking, up to 5 minutes. A phone recording is fine.
- Reels use the credits in your Astaa plan. Claude tells you the cost and asks before it starts a reel or renders a storyboard. The free plan makes Templates reels, which are captions only. Prices are at https://astaa.io/pricing.
- A Premium storyboard usually takes 15 to 25 minutes.
- Finding clips in a long podcast works on the Astaa website, not through this plugin.

## Data

Claude sends Astaa what the connector's tools need: the video link, a title, your notes, your settings, and your change requests. Astaa downloads the video from that link to edit it. Claude gets back your reels, storyboards, download links, plan, credits and account email. The plugin itself stores nothing. What Astaa keeps, and for how long, is in the privacy policy: https://astaa.io/privacy

## If something goes wrong

- **Astaa can't open the video:** share the file so anyone with the link can view it, then send the link again.
- **A style is refused:** Premium and Cinematic need a paid plan.
- **You see text but no storyboard pictures:** start a new chat, or open the reel on the website.

More help: https://astaa.io/developers or support@astaa.io

## License

The files in this plugin are under the MIT License. The Astaa name and logo, including the icon in this plugin, are not covered by it and remain the property of Astaa. The Astaa service has its own terms: https://astaa.io/terms
