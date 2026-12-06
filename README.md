This project investigates Mesut Özil's passing contributions during the 2015/16 Premier League season through the application of an Expected Threat (xT) framework. The objective is to extend beyond conventional passing and assist metrics to quantify the attacking value generated through his distribution, identifying the spatial zones from which he exerted the greatest creative influence.

The analysis was conducted in Python using StatsBomb's open event-level data, with Pandas and NumPy utilised for data manipulation, player-specific event filtering and spatial coordinate extraction. The Expected Threat methodology, developed by Karun Singh, was applied using a 12 × 8 pitch grid, assigning a value to individual passes based on the difference in Expected Threat between their origin and destination.

The accompanying visualisations were developed using Matplotlib and mplsoccer, illustrating the spatial distribution of Özil's Expected Threat generation, his ten highest-value passes and the spatial distribution of his goal-assisting passes throughout the campaign.

This repository contains the underlying Python implementation, methodological workflow and accompanying analytical visualisations, facilitating transparency and reproducibility.

Data source: [StatsBomb Open Data](https://github.com/statsbomb/open-data).

Methodological reference: [Introducing Expected Threat (xT) — Karun Singh](https://karun.in/blog/expected-threat.html).

Developed by Hasan Ali Ahmad, MSc Sports Analytics and Technologies, Loughborough University London.
