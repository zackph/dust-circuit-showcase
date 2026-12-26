# ![Dust Circuit](screenshots/dust-circuit.jpg)

**Dust Circuit** is a single-player vehicle combat game for Windows and macOS. Pick one of four cars and enter one of three arenas. Outlast 16 rivals in **Survival** or join seven bots in **8v8 Capture the Flag**. The first team to bring the flag home three times wins.

**Python** · **pygame-ce** · **ModernGL** · **GLSL** · **Blender**

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/suncrest.jpg"><img src="screenshots/suncrest.jpg" width="100%" alt="An orange Suncrest GT boosts alongside a blue rival toward the Ferris wheel at North Pier."></a><br>
      <strong>Suncrest</strong> · A sprint to North Pier
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/neon-harbor.jpg"><img src="screenshots/neon-harbor.jpg" width="100%" alt="Riptide sends a purple Shockwave through traffic as three cars explode on the wet street."></a><br>
      <strong>Neon Harbor</strong> · One Shockwave, three KOs
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/redline-canyon.jpg"><img src="screenshots/redline-canyon.jpg" width="100%" alt="A yellow Jackal clears the ramp above a red rival between the canyon walls."></a><br>
      <strong>Redline Canyon</strong> · Jackal takes flight
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/garage.jpg"><img src="screenshots/garage.jpg" width="100%" alt="The red armored Bastion on the garage turntable, with its paint choices, performance bars and Fortify ability."></a><br>
      <strong>Garage</strong> · Bastion in Cherry
    </td>
  </tr>
</table>

## 32 meters to win

It’s **2–2**. You’ve got the flag and 59 health. Vega and Echo are guarding the gate. Do you spend your Shockwave now to clear the lane, or save it for the gate?

[![A blue GT carries the flag toward two defenders in Neon Harbor. The scoreboard is tied 2–2, the gate is 32 meters away and Shockwave is ready.](screenshots/capture-the-flag.jpg)](screenshots/capture-the-flag.jpg)

*Staged in the Windows build. The arena shots use cinematic cameras, and the flag run shows the standard chase view.*

## Engineering highlights

### Teaching bots when to stop fighting

Early flag carriers would chase rivals or detour for repairs while their team waited for a point. Now, taking the flag changes a bot’s priority immediately. It steers around traffic, skips portals and picks up repairs along the way. Teammates intercept the closest threats. Both teams follow the same rules.

### Making impacts visible

The game advances the simulation in fixed steps at **120 Hz**. A lattice of 27 connected points models each chassis. A hard hit can dent a panel, send debris across the road and change how the car looks in the knockout replay.

### Lighting three different arenas

Suncrest’s glass storefronts, Neon Harbor’s wet streets and Redline Canyon’s cliffs each need different reflections. The renderer draws from **155 local panoramas** baked across the three maps. Blender handles vehicle and scenery preparation offline, so the desktop game can load the finished assets directly.

### Testing the deciding point

A team can win with one driver scoring three times or three drivers scoring once each. Automated matches check both cases, along with flag steals, respawns and a 2–2 tie that ends on the next return.
