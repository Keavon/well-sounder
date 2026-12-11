# Well Sounder

A phone web app that measures the depth to water in a well by acoustic echo. It plays a short chirp down the pipe, finds its own ping in the microphone recording (so speaker and microphone delays cancel out), finds the echo off the water, and averages many pings into one depth. The speed of sound is corrected for air temperature, humidity, pressure and CO₂ (Cramer, 1993).

Open `index.html` over https (for example on GitHub Pages) so the browser allows the microphone.
