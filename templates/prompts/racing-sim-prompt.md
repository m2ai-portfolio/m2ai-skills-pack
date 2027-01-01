# Racing sim prompt

A prompt for building a realistic racing game in Unreal Engine on a real road you pick. Copy it, replace the seven choices in brackets, and paste it into your coding agent.

```text
GOAL
Create a realistic racing game in Unreal Engine 5.9, using a real road I choose. Start with one short stretch and one car.

MY CHOICES
Road: [ROAD]
Start and end: [START AND END]
Season and time of day: [SEASON AND TIME OF DAY]
Car: [CAR]
How it should feel to drive: [HANDLING FEEL]
My computer: [PC SPECS]
Performance target: [RESOLUTION AND FRAME RATE]

WHAT TO BUILD
Get the real road line from OpenStreetMap and fit it to real elevation data. Follow the bends, climbs and banking. Match the road markings, signs, barriers and plants to the location and season.

Give the car weight. Let me feel the tires lose grip when I push too hard. Keep numbers such as weight, front and rear grip, brake balance and steering speed in a file I can edit without touching the code.

Design for a gamepad first, with keyboard controls too. Give me one button to switch between a chase camera and the driver's seat, and one that puts the car back on the road.

Include free drive and one timed run between my start and end points, with checkpoints and a finish time.

Show speed, gear, revs and run time on screen. Engine sound follows the revs. Tire sound follows grip and surface.

Save a log of every drive for a future driving coach. Each sample records time, speed, throttle, brake, steering and distance along the road. Open one log after a drive and check that every value is there.

GUIDELINES
Get a small stretch driving before adding scenery.
Spend the most detail where the driver will see it.
Use reference photos to guide light, materials and scenery.
Change one thing at a time, so we can tell what helped.

RULES
1. If any choice above is empty or still in brackets, stop and ask me before you start.
2. Use real geographic data. Find the best elevation data and aerial photos for my location, tell me what you found, and confirm they cover my stretch.
3. Spend nothing. Use original work, or free assets whose license allows commercial use. Keep a list of sources, licenses, changes and required credits, including OpenStreetMap. Leave out anything whose license you can't verify.
4. Create an original car design inspired by my choice, or use a properly licensed model. Inspect the finished car and remove any real badges.
5. Leave out traffic, opponents and damage.
6. Use a reviewer who is separate from the builder. Mark each problem blocking or minor. Placeholder shapes, missing textures, visible seams and flat colors standing in for real surfaces are always blocking.

HOW TO WORK
Package the game, then make an automatic check that launches the packaged game and drives the timed run to the finish, once from each camera.

Test on my computer with other games and builds closed. Record errors, collisions, time off the road, resolution, average frame rate and the slowest one percent of frames.

Set up three fixed cameras that match reference photos of the road, the surroundings and the car. Do at least five rounds of screenshots, criticism and fixes from those same angles.

After each fix, run the check again and compare it with the last good build. Keep that build to fall back on.

DONE MEANS
The packaged game finishes both automatic drives with no errors or collisions, and meets my performance target.
The separate reviewer reports no blocking problems.
Give me the game, launch instructions, controls, the tuning file, credits, test results and comparison pictures.
Tell me what is unfinished, what failed, and what no person has tried by hand.

```
