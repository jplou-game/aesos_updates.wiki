So yeah, we're still alive and still working on our communication.
We waited for there to be big feature improvements, but we should really just let you know what we're doing at this point.

<!--<table>
<tr>
<td><img width="100%" height="100%" alt="progress" src="https://github.com/user-attachments/assets/0dc67961-8b26-4857-b020-97dd46c2b3c9" /></td>
<td><img width="100%" height="100%" alt="progress" src="https://github.com/user-attachments/assets/0dc67961-8b26-4857-b020-97dd46c2b3c9" /></td>
</tr>
</table>-->
## Update: June to November 2026

Since June, the work has focused on the design screen experience, saving the game state, and new ship systems, with several gameplay features added along the way.
And a boatload of bug fixes. 🙃

### Design Screen
- **New hull system:** hulls are built from shapes with cutouts and openings. Hull parts are sliced automatically, and the hull's data is computed all while you're in the hull layer.
- **Hull thickness:** you can change the thickness of all hull parts at once, lock the thickness of individual parts, and see hull stats. Hull parts'position can also be set precisely from the configuration panel.
- **Moving components:** the positional grabbers can now detach and reattach ship elements seamlessly.
- **Floating parts:** we improved the visibility and back-end management of floating parts in the DS.
- **Log console:** a foldable console display lists the design actions you've taken.
- **Systems panel update:** improved UIs for the systems (power, fuel, weapons, cockpit and stabilization) and contracts, added a search bar in the component catalog.
- **Camera:** the camera zooms to fit a loaded ship, no size limit on the ship design.



### Saving and profiles
- **Several save profiles:** Manageable from the main menu.
- **Reworked saving:** the game now saves at important points (when you do it manually, when you validate a contract, this kind of things).
- **Design Autosave:** we added an autosave, no more "worked on this for 15 minutes and game crashed and it's gone" , *at least that's the goal*.

### Hangar and game flow
- **Intradiegetic design table:** the design table is now part of the hangar.
- **Fades between scenes:** level changes (free flight, contract tests, odd jobs, returning to the hangar) fade in and out. The background behind the Design Screen is blurred.
- **Showroom stands:** holographic display stands show a saved ship with optional hologram effect, scale, and rotation.
- **Ship printing machines:** "print" your design directly in the hangar/free flight scene to pilot or showcase them. 
- **Hangar state saved:** the hangar's state is saved with your profile.

### Ships and combat
- **Cargo:** cargo bays and clamps let you grab, move and load containers onto ships. Comes with related contract tasks.
- **Kinetic impact:** missiles and bullets now apply some force on movable objects they encounter. 

### In active development
- **Hangar as the main scene:** we're making the hangar scene (the free piloting scene) the real hub for the game: your ships, your designs, showroom stands, a full, extensive design rework.
- **Advanced stabilization:** a stabilization system with a hover mode in gravity areas.
- **New hull elements:** cylinder, extrusions.
- **Turrets:** rewamped from before.
- **New hangar layout:** in blockout stage for now.
- **Add stuff to do in the hangar/free flight scene**: "minigames" for your piloting skills, set personal records, etc.

### Experimental/Proof of Concept
- **Infinite space exploration:** chunk-based position management. There definitely is something to do there, especially since if we use Godot as-is, the playable area limits are fairly small before we see floating-point rounding errors affecting graphics and gameplay. (being more than 4km away from the spawn can happen relatively easily event when you're only going at hundreds of km/h in an asteroid field).