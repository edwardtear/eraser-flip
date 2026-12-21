# Eraser Flip

A 3D browser game of the school-desk eraser flip. Flick your eraser and land it on your friend's, or knock it off the desk.

Open `index.html` through any static web server (for example GitHub Pages). Everything runs in the browser; progress is saved in local storage.

## Playing online

Tap **Play a friend online** on the home screen. One player makes a room and shares the 4-letter code or invite link; friends type the code. The browsers connect directly to the room maker's with [PeerJS](https://peerjs.com), using the free public PeerJS matchmaking server, and the room maker's phone passes moves on to everyone else and plays the bots, so there is no game server to run.

## 2 v 2

Pick **2 v 2 team match** to play with a bot teammate against two bots, or pick **2 v 2** on the online screen to play with up to 3 friends. The room maker can tap two seats to swap them, then starts the match whenever they like; bots fill any empty seats. Pin a rival or knock it off the desk to take it out of the round. The first team to knock out both rivals wins the round. If a friend leaves mid-match, a bot takes their seat.

The player whose turn it is runs the physics and sends the result, so every screen always agrees. Online matches don't earn coins or count for challenges and the league.

Some school or office networks block direct connections; mobile data usually works.

See `CREDITS.md` for third-party assets and libraries.
