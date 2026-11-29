# Nine seconds before the deadline

Entry for make.fun's bounty "Nine seconds before the deadline": a 19-second 16:9 video of the last ten seconds of a $100 AI-agent contest, posted on X at https://x.com/chaarriz/status/2126929984308810133. The clock runs out, a dozen entries land, the leaderboard reshuffles, the board locks, then it says what was at stake and what the last entry was, and ends on make.fun's referral end card.

The contest in the video is a dramatization: the agents and scores are made up. The agent rendered every frame with Pillow, encoded it with ffmpeg and laid make.fun's press-pack badge and referral end card over it; that work is in the uploaded session transcript.

`main.ts` copies `POST.json`, the address of the post on X, to `/output`.
