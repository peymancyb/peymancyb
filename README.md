# Peyman Ghazvini

I’m a senior software engineer based in Germany. I build Android apps in Kotlin and web apps in TypeScript.

[LinkedIn](https://www.linkedin.com/in/peyman-ghazvini) · [YouTube](https://www.youtube.com/@peymanghazvini8799) · [Email me](mailto:paymanghazvini@yahoo.com) in English or Armenian

## Projects

<table>
  <tr>
    <td align="center" width="94"><a href="https://roomtone-peymancyb.web.app/"><img src="assets/roomtone.png" width="68" height="68" alt="RoomTone"></a></td>
    <td>
      <strong><a href="https://roomtone-peymancyb.web.app/">RoomTone</a></strong> · Kotlin · Android<br>
      One Android phone streams a song to the others over local Wi-Fi. They play it in sync, even on a hotspot with no internet connection.<br>
      <a href="https://play.google.com/store/apps/details?id=local.roomtone">Google Play</a> · <a href="https://www.youtube.com/watch?v=6Hu0n2vvJDY">Watch the demo</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="94"><a href="https://orbit-ludo-70333.web.app/"><img src="assets/orbit-ludo.png" width="68" height="68" alt="Orbit Ludo"></a></td>
    <td>
      <strong><a href="https://orbit-ludo-70333.web.app/">Orbit Ludo</a></strong> · Kotlin · Jetpack Compose<br>
      A version of Ludo for two to six players. You can pass one phone around the table or share a room code and play online.<br>
      <a href="https://play.google.com/store/apps/details?id=game.orbitludo">Google Play</a> · <a href="https://www.youtube.com/watch?v=IOZGu3MeDA0">Watch gameplay</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="94"><a href="https://saw-master.web.app/"><img src="assets/saw-master.png" width="68" height="68" alt="Saw Master"></a></td>
    <td>
      <strong><a href="https://saw-master.web.app/">Saw Master</a></strong> · React Native · Canvas 2D<br>
      A log rolls past a circular saw. You tap as each chalk mark reaches the blade. The closer the cut, the higher the score.<br>
      <a href="https://play.google.com/store/apps/details?id=com.sawmaster.game">Google Play</a> · <a href="https://www.youtube.com/watch?v=PCjjiH-m6so">Watch gameplay</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="94"><a href="https://lovelock.love/"><img src="assets/love-lock.png" width="68" height="68" alt="Love Lock"></a></td>
    <td>
      <strong><a href="https://lovelock.love/">Love Lock</a></strong> · React · Firebase<br>
      A letter for your partner, protected by a passcode. You can send a link or print a small card with a QR code and slip it into a gift.<br>
      <a href="https://lovelock.love/">Open Love Lock</a>
    </td>
  </tr>
</table>

## Keeping RoomTone in sync

An early version of RoomTone would skip part of a song when a phone fell more than 160 ms behind. The player was clearing its buffer and restarting, so it threw away audio it hadn’t played yet.

I changed it to let the slower phone catch up. It temporarily plays up to 5% faster, which raises the pitch a little but avoids the skip.
