# CulDeScore
This measures how connected a certain region of road network is scaling from -1 to 1, with -1 being most residential roads being culdesacs, and 1 being nearly grid-like

As of now the limits of what counts within a res 8 h3 hexagon is 1500m of road along with 10 intersections nodes in the 'pilot' mode.

Intersections are consolidated at 10m 

CNN square is 500m x 500m

bins for scoring are: [-1.0, -0.5), [-0.5, -0.2), [-0.2, 0.2), [0.2, 0.5), [0.5, 1.0] (right=False, include_lowest=True)
