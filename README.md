# Peyman Ghazvini

I’m a senior software engineer based in Germany. I build native Android apps in Kotlin and develop web applications with TypeScript, React and Node.js.

[LinkedIn](https://www.linkedin.com/in/peyman-ghazvini) · [YouTube](https://www.youtube.com/@peymanghazvini8799) · [Email me](mailto:paymanghazvini@yahoo.com) in English or Armenian

## Selected projects

<table>
  <tr>
    <td align="center" width="94"><a href="https://roomtone-peymancyb.web.app/"><img src="assets/roomtone.png" width="68" height="68" alt="RoomTone"></a></td>
    <td>
      <strong><a href="https://roomtone-peymancyb.web.app/">RoomTone</a></strong> · Kotlin · Android<br>
      RoomTone synchronises music playback across Android phones on a local Wi-Fi network. One device streams the audio directly to the others, eliminating the need for an internet connection.<br>
      <a href="https://play.google.com/store/apps/details?id=local.roomtone">Google Play</a> · <a href="https://www.youtube.com/watch?v=6Hu0n2vvJDY">Watch the demo</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="94"><a href="https://orbit-ludo-70333.web.app/"><img src="assets/orbit-ludo.png" width="68" height="68" alt="Orbit Ludo"></a></td>
    <td>
      <strong><a href="https://orbit-ludo-70333.web.app/">Orbit Ludo</a></strong> · Kotlin · Jetpack Compose<br>
      Two to six players can share a single device or join a private game online. If a player disconnects, Orbit Ludo reserves their seat so they can return to the same match.<br>
      <a href="https://play.google.com/store/apps/details?id=game.orbitludo">Google Play</a> · <a href="https://www.youtube.com/watch?v=IOZGu3MeDA0">Watch gameplay</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="94"><a href="https://saw-master.web.app/"><img src="assets/saw-master.png" width="68" height="68" alt="Saw Master"></a></td>
    <td>
      <strong><a href="https://saw-master.web.app/">Saw Master</a></strong> · React Native · Canvas 2D<br>
      Players time their cuts as logs move past a circular saw. Each cut is scored by its distance from the nearest chalk mark, with bonuses for sustained accuracy.<br>
      <a href="https://play.google.com/store/apps/details?id=com.sawmaster.game">Google Play</a> · <a href="https://www.youtube.com/watch?v=PCjjiH-m6so">Watch gameplay</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="94"><a href="https://lovelock.love/"><img src="assets/love-lock.png" width="68" height="68" alt="Love Lock"></a></td>
    <td>
      <strong><a href="https://lovelock.love/">Love Lock</a></strong> · React · Firebase<br>
      Love Lock lets couples exchange passcode-protected letters, photos and videos. A letter can also be shared through a printed QR code tucked inside a card or gift.<br>
      <a href="https://lovelock.love/">Open Love Lock</a>
    </td>
  </tr>
</table>

## Audio synchronisation in RoomTone

Each phone has its own audio clock. Even when several devices start playing a track at the same moment, their playback positions can gradually drift apart.

In early versions of RoomTone, a timing difference of more than 160 ms triggered a buffer reset. The reset discarded audio that had yet to play, causing a noticeable skip.

I replaced the reset with a gradual correction. Each phone compares its playback position with the host’s timeline and adjusts its playback rate by up to 5% in either direction. Playback continues uninterrupted, though the pitch shifts slightly during correction.
