We're still alive and active *and still working on our communication*.
We waited for there to be big feature improvements, but we should really just let you know what we're doing more frequently.
So ! Here's an update.

<table>
<tr>
<td align="center"><img width="75%%" height="75%" alt="progress" src="https://github.com/user-attachments/assets/0dc67961-8b26-4857-b020-97dd46c2b3c9" /></td>
</tr>
</table>

# Update: June to November 2026

Since June, work was focused on the design screen experience, saving the game state, and new ship systems, with several gameplay features added along the way.
And a boatload of bug fixes. 🙃

## Design Screen
- **New hull system:** hulls are built from shapes with cutouts and openings. Hull parts are sliced automatically, and the hull's data is computed asynchronously all while you're in the hull layer.
- **Hull thickness:** you can change the thickness of all hull parts at once, lock the thickness of individual parts, and see hull stats. Hull parts' position can also be set precisely from the configuration panel.
- **Moving components:** the positional grabbers can now detach and reattach ship elements seamlessly.
- **Floating parts:** we improved the visibility and back-end management of floating parts in the Design Screen.
- **Log console:** a foldable console display lists the design actions you've taken.
- **Systems panel update:** improved UIs for the systems (power, fuel, weapons, cockpit and stabilization) and contracts, added a search bar in the components catalog.
- **Camera:** the camera zooms to fit a loaded ship, no size limit on the ship design.

<table>
<tr>
<td><img width="50%" height="50%" alt="log_console" src="https://github.com/user-attachments/assets/cb7e4c6b-7320-420b-a439-fc5b528ffb54" /></td>
<td><img width="50%" height="50%" alt="533_ttw" src="https://github.com/user-attachments/assets/526e599a-c899-470a-92bf-63cdb9c0c7e8" /></td>
</tr>
<tr>
<td><img width="50%" height="50%" alt="533_search" src="https://github.com/user-attachments/assets/865b205a-432e-40d3-9207-f3bfb8e2c809" /></td>
<td><img width="100%" height="100%" alt="554_spic_ui_1" src="https://github.com/user-attachments/assets/fbddd09b-bdcd-47e1-8356-fac860161481" /></td>
</tr>
<tr>
<td><img width="100%" height="100%" alt="554_opacity" src="https://github.com/user-attachments/assets/95b43c25-e910-4d60-b5b3-ea6639e28164" /></td>
<td><img width="100%" height="100%" alt="554_cockpit_view" src="https://github.com/user-attachments/assets/5e88de89-bc95-4f3c-b97a-64e021832e3e" /></td>
</tr>
</table>

## Saving and profiles
- **Several save profiles:** Manageable from the main menu.
- **Reworked saving:** the game now saves at important points (when you do it manually, when you validate a contract, this kind of things).
- **Design Autosave:** we added an autosave, no more "worked on this for 15 minutes and game crashed and it's gone", *at least that's the goal*.

## Hangar and game flow
- **Intradiegetic design table:** the design table is now part of the hangar.
- **Fades between scenes:** level changes (free flight, contract tests, odd jobs, returning to the hangar) fade in and out.
- **Showroom stands:** holographic display stands show a saved ship with optional hologram effect, scale, and rotation.
- **Ship printing machines:** "print" your design directly in the hangar/free flight scene to pilot or showcase them. 
- **Hangar state saved:** the hangar's state is saved with your profile.

<table>
<tr>
<td><img width="100%" height="100%" alt="print_ship_2" src="https://github.com/user-attachments/assets/0ae1bde3-cd9c-4e43-a9c7-c20caebbebb6" /></td>
</tr>
</table>


## Ships and combat
- **Cargo:** cargo bays and clamps let you grab, move and load containers onto ships. Comes with related contract tasks.
- **Kinetic impact:** missiles and bullets now apply some force on movable objects they encounter. 

<table>
<tr>
<td><img width="100%" height="100%" alt="kinetic_shots" src="https://github.com/user-attachments/assets/038f570b-78e1-4138-bdf5-8de09610aa5d" /></td>
<td><img width="100%" height="100%" alt="cargo_1" src="https://github.com/user-attachments/assets/510d7c85-5394-4625-88f3-0a378d14ea01" /></td>
</tr>
<tr>
<td><img width="100%" height="100%" alt="cargo_2" src="https://github.com/user-attachments/assets/e6d23c0f-af46-43d6-bd7e-d2728a1d1614" /></td>
<td><img width="100%" height="100%" alt="clamp_1" src="https://github.com/user-attachments/assets/d4f1fcf1-0aba-4249-ab5d-56c840aaf8bd" /></td>
</tr>
</table>

## In active development
- **Hangar as the main hub:** we're making the hangar scene (the free piloting scene) the real hub for the game: your ships, your designs, showroom stands, contracts, a full, extensive design rework.
- **Advanced SAS:** a stabilization system with a hover mode in gravity areas.
- **New hull elements:** cylinder, extrusions, plaques.
- **More flexible hull rotations:** better snapping, rotation gizmo, free rotation values.
- **New hangar layout:** at block-out stage for now.
- **Add stuff to do in the hangar/free flight scene**: "minigames" for your piloting skills, set personal records, etc.

## Experimental/Proof of Concept
- **Infinite space exploration:** chunk-based position management. There definitely is something to do there, especially since due to native Godot (our game engine) limitations, the playable area limits are fairly small before we see floating-point rounding errors affecting graphics and gameplay. (being more than 4km away from the spawn can happen relatively easily even when you're only going at hundreds of km/h in an asteroid field).

# Next in line

1. Everything that's in active development.
2. Use the playtest feature of Steam, and get people from our [Discord server](https://discord.com/invite/6vEUW6yqg5) on board for this.
3. Publish short-to-mid-term roadmap.
