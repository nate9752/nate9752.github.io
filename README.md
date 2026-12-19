# Nathen Carey


Aeronautical and Astronautical Engineer 

## About Me
I am a recent engineering graduate with both a Bachelors and Masters in Aeronautical and Astronautical Engineering. I have two and a half years of experience working in aircraft and engine performance at a company called JetZero. This site will display some of my personal projects, any papers I end up writing papers, and some random hobby accomplishments. 

BS - 2024 - Purdue University 

MS - 2026 - Purdue University

[Download My Resume](https://github.com/nate9752/nate9752.github.io/raw/main/CareyNathen.Resume.pdf)


## Projects

### 1. High Speed Flow Over Parameterized Walls
- Meshing, simulation, and post processing done in Ansys FLUENT.
- Worked to match results to a 2024 paper by Nicholson et. al. 
- Simulated supersonic flow over forward and backwards facing walls.

<img src="images/backwards.png" width="800">
<img src="images/forward.png" width="800">
<img src="images/mesh.png" width="800">






### 2. Senior Design - DBF
- Worked alongside a team of engineers to design and build an RC fixed wing aircraft.
- Performed detailed aerodynamic design and stability analysis using XFLR5.
- Aircraft sized using my own sizing code, JZ-Wannabee. After the successful flight of our RC aircraft, I continued developing my sizing code into a much larger project (more details in the my "hobbies" section).

<p float="left">
  <img src="images/wireframe.png" width="350">
  <img src="images/aeroplots.png" width="350">
</p>




### 3. Reditus Research Assistant
- Utilized Pointwise and SU2 to simulate high speed flow over wavy wall geometries.
- Sought to match flow parameters and boundary layer development to values seen in Jonathan Gaskin's DNS Data.
- Long term research goal was to determine a model for heat flux, as rough geometries don’t intrinsically follow the common assumption that heat flux is aligned with the mean temperature gradient.


<p float="left">
  <img src="images/wavymesh.png" width="350">
  <img src="images/uplus.png" width="300">
  <img src="images/surfacecontour.png" width="325">
</p>



## Hobbies 

### Rubik's Cube
I've been solving the Rubik's Cube since I was in 5th grade. When I started, I used a very standard method that anyone could pick up and use (it literally comes in the box with a normal Rubik's Cube brand toy). This beginners method only needed 10-15 algorithms, and I used it for quite a few years. My average always stuck around 40 seconds, and I was pretty happy with this until about halfway through college. I picked up the CFOP algorithm (cross, first 2 layers, orientation, and permutation), and after memorizing around 100 new algorithms, my average dropped to ~27 seconds. Now, I am right around 23 seconds, with an unrecorded personal best of 14 seconds. I've recently started uploading my solves on YouTube. I'll try to upload every week or so, mostly if I'm able to get my average down. 

[Link To My YouTube](https://www.youtube.com/@nate_9752)

I'll also probably end up posting some other types of videos on my channel, maybe some engineering lecture content or some drone flight footage, RC aircraft builds, etc.

### RC Aircraft

I recently undertook a code development / update process for the aircraft sizing script I wrote in senior design (DBF) at Purdue. I wanted this new code to be able to build up the geometry for a Blended Wing Body (BWB). The BWB is a particularly tricky aircraft to manufacture, so I had to entirely start from scratch with my geometry parametrizing process. Currently, I am in the build process for version 1 of what I am calling Storm. Storm will be a pusher-single-prop aircraft that will utilize the advantages provided by the BWB airframe, and will also serve as a refresher in my own knowldege on RC aircraft manufacturing. My current plan is to 3D print the airframe, and to fly by the end of the year (2026). 

Storm is both the name of the aircraft, as well as the new sizing program I developed. The code is written entirely in MATLAB but takes advantage of some python tools to call to external software such as Fusion360 and OpenVSP. Once an airframe is inputted, a propulsion system trade study is performed using a database of motors, batteries, propellers, etc, and can arrive at a design solution that either maximizes in flight speed, as built mass, or flight endurance. Storm's results have not been verified in flight tests yet, but I hope to accomplish this soon. 


<p float="left">
  <img src="images/aerobreakdown.png" width="350">
  <img src="images/3view.png" width="300">
  <img src="images/airfoilselection.png" width="325">
</p>

Project update (12/19/26):
- 3D prints have been completed, PLA weight total within 5% of conceptual estimates.
- Propulsion system arrived, did a full test with transmitter, receiver, ESC, LiPo battery, motor, and thankfully I didn't light my bedroom on fire.
- Currently gluing the aircraft together, see build progress pics below.

<p float="left">
  <img src="images/separated geom.png" width="350">
  <img src="images/centerbody blend.png" width="300">
  <img src="images/outboard wings.png" width="325">
</p>



