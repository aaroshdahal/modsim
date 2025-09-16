# Whale Movement and Ship Strikes Simulation

A comprehensive simulation model to study the interactions between ships and whales in the Santa Barbara Channel, focusing on collision prevention and marine conservation.

## Team 13 - CSE 6730 Modeling and Simulation

**Team Members:**
- Zexin Chen
- Aarosh Dahal
- Youndo Do
- Bryan Kim
- Haoyun Li
- Juntian Wang

## Overview

This project simulates the complex interactions between ship traffic and whale movements within the Santa Barbara Channel using Python and matplotlib. The simulation aims to understand and visualize the dynamics of whale movements and ship traffic to potentially mitigate collisions and improve conservation efforts for marine life while maintaining efficient maritime traffic.

## Key Features

- **Whale Behavior Modeling**: Implementation of the Boids algorithm to simulate natural whale movement patterns including migration, feeding behaviors, and social interactions
- **Ship Traffic Simulation**: Realistic ship movement patterns based on Global Maritime Traffic Density Service data
- **Collision Detection**: Advanced collision mechanics to identify ship-whale encounters and risk areas
- **Seasonal Migration**: Dynamic whale population distribution based on seasonal patterns
- **Interactive Visualization**: Real-time simulation interface with time controls and visual indicators

## Technical Implementation

### Core Components

1. **Whale Class**: Implements Boids model with three key behaviors:
   - Separation: Maintaining distance from neighbors
   - Alignment: Moving in average direction of neighbors
   - Cohesion: Moving toward center of mass of neighbors

2. **Ship Class**: Models different vessel types (cargo, tanker, cruise, passenger, fishing) with:
   - Type-specific movement patterns
   - Route generation based on real maritime data
   - Speed and maneuverability characteristics

3. **Domain Area**: Santa Barbara Channel environment modeling:
   - 700 x 360 km simulation area (approximately 1 km² per pixel)
   - Water, shallow shore, land, and port designations
   - Environmental constraints for realistic movement

4. **Collision Mechanics**:
   - Risk areas (5 km proximity threshold)
   - Collision detection using geometric algorithms
   - Visual indicators for different risk levels

### Simulation Parameters

- **Simulation Duration**: Full year (8760 hours)
- **Time Step**: Hourly updates
- **Whale Population**: Dynamic based on seasonal patterns (29% ARS behavior)
- **Ship Types**: 5 categories with realistic distribution
- **Area**: Santa Barbara Channel and surrounding 300 km

## Results

The simulation yields several key insights:

- **Average Collisions**: 35.33 whale-ship collisions per year
- **Seasonal Variation**: Highest risk in winter (16.67 collisions), lowest in spring (1.67 collisions)
- **Speed Impact**: Optimal speed restrictions at 18 km/h (10 knots) base speed
- **Vessel Size**: Large ships (cargo, cruise, tanker) pose higher collision risk
- **Geographic Patterns**: Collision hotspots 100-360 km from coastline

## Usage

The simulation provides an interactive interface with:
- Time slider for navigation through the year
- Visual representation of whales, ships, risk areas, and collisions
- Real-time updates showing seasonal migration patterns
- Statistical output for collision analysis

## Applications

This simulation framework supports:
- Maritime policy development
- Ship speed regulation analysis
- Route optimization for whale protection
- Seasonal restriction planning
- Marine conservation strategy evaluation

## Future Enhancements

- Enhanced ship behavior models with real-time adjustments
- Additional environmental factors (water temperature, prey abundance)
- Machine learning for collision hotspot prediction
- Dynamic management area simulation
- Integration with real AIS data streams

## Documentation

For detailed technical information, methodology, and experimental results, see [`whale_ship_simulation_report.pdf`](whale_ship_simulation_report.pdf).

## Dependencies

- Python 3.x
- matplotlib
- numpy
- Additional scientific computing libraries as specified in the full report

## License

This project was developed as part of CSE 6730 coursework at Georgia Institute of Technology.

## Contact

For questions or collaboration opportunities, please refer to the team members listed above or the original project repository referenced in the technical report.