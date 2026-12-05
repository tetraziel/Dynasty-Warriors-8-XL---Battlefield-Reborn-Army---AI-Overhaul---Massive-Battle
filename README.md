Reborn Army: Conquest
Update 1.2.03

One unified tool for the supported English, Japanese, Traditional Chinese and Simplified Chinese editions of DYNASTY WARRIORS 8: Xtreme Legends Complete Edition.

This update includes the latest gameplay features, power auras, green healing flames and localized custom notifications.

How to activate the mod
1. Close the game and the previous tool before updating.
2. Extract the entire ZIP archive. Keep the runtime and native_profiles folders alongside DW8ArmyAI.exe.
3. Start the game and remain at the main menu.
4. Launch DW8ArmyAI.exe.
5. If necessary, browse to the Launch.exe that actually runs your game.
6. Click Check Compatibility. The tool identifies the appropriate language profile.
7. Click Install Compatibility if offered. This step requires your confirmation; checking compatibility alone does not install the profile.
8. Select your preferred options, then press Start. A green connection indicator confirms that the tool has connected successfully.
9. Begin a new battle so features that activate during loading can initialize correctly.
Additional information
- The Chinese profile supports both Traditional and Simplified Chinese. The compatibility result may display Traditional Chinese version for either edition.
- Select either Battlefield Reinforcements 10 plt or 30 plt; these options cannot run together.
- Apply Settings updates an active session. Save Settings remembers your selections but does not activate the mod.
- Click the ? buttons for explanations of each section.
- Run only one Army & AI tool instance at a time.
If compatibility fails or the indicator remains red, use Copy Result and Save Diagnostic Report, then send me the results.

Discord: arcaraziel

📢 Why This Mod Is Now Available on GitHub

Due to numerous requests from Nexus Mods users, I have decided to make this mod available on an alternative platform.

Unfortunately, Nexus Mods has not responded to my requests for a review of the mod, despite multiple follow-up messages and emails. More than two weeks have passed without any meaningful response or update.

Rather than keeping the community waiting indefinitely, I have decided to publish my work here on GitHub, allowing players to access, download, and enjoy the mod without further delays.

Thank you to everyone who has shown interest, provided feedback, and supported this project. Your enthusiasm is what keeps me developing and improving it.



— Arcaraziel



Main features
Your personal army
Fight alongside up to 120 personal soldiers, organized into four squads. Their availability remains subject to native group capacity and battle conditions.
Personal squads receive map markers, native HUD command icons and in-game order messages.
Position-defense commands
Use the key assigned to Command Bodyguard 4, normally Q, to cycle through three orders:
First press: two squads defend your current position.
Second press: those squads remain at the first position, while the other two defend your new position.
Third press: all personal squads follow you again.
This lets you leave troops protecting a captured position while you move elsewhere.
Bodyguards in Story Mode
Adds two fixed generic support officers to Story Mode: Unit Commander and Assault Captain.
They appear as bodyguards and use the native bodyguard menu for battlefield orders. These are predefined support officers, rather than freely selectable playable characters.
Bodyguard armies
Each available bodyguard can receive up to 120 additional soldiers, organized into four squads. This does not require the bodyguard to possess a troop-summoning battle skill.
Their armies operate separately from your personal squads. Available group slots and native construction rules still limit how many soldiers can be added.
Improved bodyguard orders
Secure Base becomes repeatable, with dashes replacing its remaining-use number in the tested menu.
Mobilize allows you to select a destination point. After reaching it, the guard resumes advancing against enemies—even when the selected location contains no base to capture.
The modified Secure Base shortcut can cycle through Secure Base, Mobilize and Guard, while ordinary Mobilize and Guard shortcuts retain their native behavior.
Gate reinforcements and morale
Added armies replenish through eligible native gates, with an independent 30-second minimum wait for the player and each bodyguard army. Travel time follows that wait, and native restrictions can delay a wave further.
When morale-based replenishment is enabled, the blue share of the morale bar determines the replenishment target:
Allied morale	Replenishment target
Below 40%	Up to 30 soldiers
40% to below 50%	Up to 60 soldiers
50% to below 75%	Up to 90 soldiers
75% or higher	Up to 120 soldiers
A drop in morale does not automatically remove surviving soldiers.
More reactive AI and revised officer targeting
Aggressive AI Global combines the three tested AI behavior changes with the infantry-damage correction and officer-targeting adjustments.
Enemy officers can prioritize recognized concentrations of nearby allied infantry, including troops outside your personal army. The tested crowd condition uses at least 50 allied soldiers within 1,200 game units, alongside a 2,000-unit player-pursuit limit.
These changes target behavior without switching the entire game to a higher difficulty or applying a blanket damage and defense multiplier.
Added bodyguard infantry is also treated as ordinary soldiers in the verified officer-damage calculation. This correction does not directly rewrite their HP or defense statistics.
Rebalanced offscreen battles
Tactical abstract parity removes a tracked difficulty-based rank advantage from the verified offscreen battle coefficients.
Offscreen zone forces adds eligible troop and officer quantities to the zone comparison. Each officer contributes the equivalent of 50 soldiers, while morale contributes up to ±25%.
These options give numerical support and positioning more influence. Native events and other battle rules still affect the outcome.
Ambition Mode changes
30-minute battles: increases the initial time limit of fresh Ambition battles.
Disable time bonuses: suppresses the tested officer-defeat and 100-KO time rewards, preventing those bonuses from reducing an extended timer to the original cap.
Returning Duel battles: after collecting all 20 decorative camp symbols, restores random eligible Duel choices for battles 3, 6, 9 and so on.
Configurable material rewards: modified Duel material results receive a base ×2, followed by your chosen difficulty percentage. For example, 100% gives ×2 overall, while 150% gives ×3.
Officer material drops: eligible officer defeats in modified Duels award one additional Facility Material and one additional Weapon Material.
Fresh bodyguards each battle — experimental: attempts to restore selected guards for the next fresh Ambition battle, including defeated guards. Enable it before the series. Its return and HP behavior still require further live testing.
Population and display options
Choose Native, +50% or +100% troop density for eligible existing groups, request full squad membership, extend tested NPC activity distances and adjust NPC request budgets.
Fog Distance 100000 extends verified distance calculations under the supported graphics settings.
Request-budget values are not counts of simultaneously visible soldiers. These options do not expand the native engine pools. The engine can still limit which NPCs are active or rendered.
Saved preferences and built-in help
The public tool includes a saved executable selector, Save Settings, clear status messages and a separate help window for each section. Developer scan/check controls and the debug panel are omitted.
New features in Update 1.2.03
Siege Base
A strategic objective for Ambition Mode that replaces the Call Base’s regular reinforcements with sustained fire-arrow barrages.
- The controlling army receives a 25% morale bonus.
- Barrages target two hostile bases and move to new targets as those bases are captured.
- When no other bases remain, the barrage advances toward the enemy commander’s position.
- Fire arrows cause real damage, with visible effects when the player is nearby.
- Targeted siege weapons can be destroyed after two minutes of continuous bombardment.
- Queued notifications announce ownership and captures, with the appropriate notification sounds.
Available in Subjugation, Great Battle, Mock Battle and Duel. Xuchang and Chang’an are excluded because of their enclosed environments.
Officers Count KO
Bodyguards and enemy officers become stronger through their performance during battle.
- KO credit includes their group’s kills: one soldier counts as 1 KO, while one defeated officer counts as 50 KO.
- Nearby friendly troops can contribute to their progression. Bodyguards near the player also receive 40% credit for nearby player kills.
- Every 100 KO adds 10 soldiers’ worth of strength in offscreen combat, with continued progression beyond the final onscreen tier.
- Native notification banners announce KO milestones and power increases.
Onscreen bonuses increase attack, defense and effective HP:
Mode	First tier: +25%	Second tier: +50%	Final tier: +100%
Ambition	100 KO	200 KO	400 KO
Story and Free	200 KO	400 KO	500 KO


The first two tiers display a fire aura. The final tier adds red electricity.

In Story Mode, Unit Commanders receive both onscreen and offscreen progression; Assault Captains receive offscreen progression only.
Enemy Commander Offscreen Death
An optional setting for Ambition Mode that allows allied officers and troops to defeat the enemy commander outside the player’s camera view.

The commander receives up to 50% additional resistance, which decreases when outnumbered. This makes surrounding the commander and coordinating allied attacks a viable way to win while the player handles another front.
Battlefield Reinforcements — 10 plt and 30 plt
Create reinforcement bases and build an army that fights across the battlefield.
- Press the top-row 4 key to establish an allied base.
- Begin with one available checkpoint and earn additional capacity or reserves every 400 player KO.
- Each faction can maintain up to three active reinforcement bases.
- Bases have a 30-member shield garrison, including their Base Captain Assault.
- Reinforcement platoons pursue hostile objectives and continue fighting independently after their originating base is destroyed.
- Minimap triangles identify allied and enemy checkpoints.
- Nearby allied bases provide emergency healing up to 25% of maximum HP, indicated by green flames.
10 plt: Each base supports up to 10 mobile platoons. In Ambition, each faction requests one platoon every 10 battle seconds.

30 plt: In Ambition, each base supports up to 30 mobile platoons. Allied reinforcements still request one platoon every 10 seconds, while enemy reinforcements can request up to 10 platoons per wave across their active bases.

Story and Free Mode retain the 10-platoon limit per base with either option. Enemy-created reinforcement bases are exclusive to Ambition.

Choose either 10 plt or 30 plt — the two options are mutually exclusive.

Tactical Skills Offscreen
Makes Ambush, Fire Attack and Venom Trap affect combat outside the player’s camera in Free and Ambition Mode.
- Ambush: immediately reduces enemy offensive effectiveness by up to 15%, gradually fading during its remaining duration.
- Fire Attack: progressively weakens exposed enemy formations, reaching up to 20% reduced effectiveness after approximately 10 seconds of continuous exposure.
- Venom Trap: progressively weakens exposed formations, reaching up to 15% reduced effectiveness after approximately 15 seconds.
These effects influence the ongoing battle. Troops and officers still need to fight to defeat the weakened enemy.

Combine your bodyguards’ skills strategically:
- Ambush + Fire Attack: Ambush provides immediate disruption while Fire Attack builds its effect. As Ambush fades, the stronger fire penalty can take over, creating an opportunity for your troops to counterattack.
- Ambush + Venom Trap: Ambush provides immediate weakening while poison develops, maintaining pressure on enemy formations during a prolonged engagement.
For each formation, the strongest active penalty applies. The percentages are not added together: the advantage comes from timing, overlapping coverage and supporting your troops while the enemy is weakened.

Repeated applications of the same skill have diminishing effectiveness, encouraging coordinated skill combinations instead of repeatedly using one ability.

Requirements
Windows 10 or Windows 11, 64-bit. The included runtime does not support 32-bit Windows.
Dynasty Warriors 8: Xtreme Legends Complete Edition for PC, with an executable matching the currently supported build. Development and testing used my Steam PC installation.
Keep the complete extracted tool folder together. No separate Python installation is needed.
Use the game’s Characters: Many setting for the extended NPC activity features. Read the Population and display help for the Fog option’s additional conditions.
Run only one instance of the Army & AI tool against the game at a time.
Executable names and paths containing Chinese, Japanese or other Unicode characters are supported. However, different regional builds, updates or modified executables may require a separately verified compatibility profile. Selecting an executable does not automatically make its internal code compatible.
Larger population, activity and display settings can increase hardware demands. Some changes require a new battle or a native view update before their effect becomes visible.
If you report a problem, please include your Windows version, game edition, selected options and any error message shown by the tool.

Shout outs
Thank you to everyone who tries the mod, shares feedback and helps me learn. This is my first large project, and constructive criticism is always appreciated.
Special thanks to Player436 and PythWare for their earlier research. Their work gave me valuable material to study and helped me understand the systems behind this project.
