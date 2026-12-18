# Ian Musembi

I study mechanical engineering at Seoul National University and graduate in February 2027. For my undergraduate thesis I work in the Advanced Energy Systems Lab on simulation and control for EV battery preconditioning before DC fast charging.

The thesis compares a PPO controller with a rule-based one for preheating, using SUMO traffic, a GT-SUITE vehicle and battery model, and a reduced-order battery surrogate.

The bigger question behind it, and what I am working on this winter: many preconditioning controllers hold the target pack temperature fixed, but the temperature that minimizes total stop time (driving plus charging) may change with charger power, arrival SOC and ambient conditions. I am setting up the simulation stack to test that hypothesis. It is not a result yet.

## Projects

- **ev-battery-preheat-control**: thesis code. SUMO traffic generation, a reduced-order battery surrogate, and PPO versus SOC-aware preheating control, with synthetic demonstration data.
- **JengaCap Mechatronics Contest SNU 2025**: Arduino-based reverse-vending cap remover with IR sensing, servo lock and DC drive. Hyundai Grand Prize at the SNU mechatronics contest.
- **Hyundai Smart Mobility Camp 2025**: LEGO SPIKE autonomous mini-car with lane following, traffic-light stop and go, and auto-parking. 3rd place.

## Tools

Python, SUMO and TraCI, FMPy, Stable-Baselines3, MATLAB and Simulink, C++ and Arduino
