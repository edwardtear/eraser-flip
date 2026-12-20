# Eraser Flip

A 3D browser game of the school-desk eraser flip. Flick your eraser and land it on your friend's, or knock it off the desk.

Open `index.html` through any static web server (for example GitHub Pages). Everything runs in the browser; progress is saved in local storage.

## Playing online

Tap **Play a friend online** on the home screen. One player makes a room and shares the 4-letter code or invite link; the other types the code. The two browsers connect directly with [PeerJS](https://peerjs.com), using the free public PeerJS matchmaking server, so there is no game server to run.

The player whose turn it is runs the physics and sends the result, so both screens always agree. Online matches don't earn coins or count for challenges and the league.

Some school or office networks block direct connections; mobile data usually works.

See `CREDITS.md` for third-party assets and libraries.
