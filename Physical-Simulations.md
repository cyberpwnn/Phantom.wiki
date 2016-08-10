# Simulate gravity to many objects
``` java
//Make orbs
Orb o1 = new Orb(Location l);
Orb o2 = new Orb(Location l);
Orb o3 = new Orb(Location l);

//Create a simulation
PhysicalSimulation sim = new PhysicalSimulation();

//Attach physical objects
sim.attach(o1);
sim.attach(o2);
sim.attach(o3);

//Start with a tick delay of 0 (20tps)
sim.start(0);

//Stop the simulation
sim.stop();
```