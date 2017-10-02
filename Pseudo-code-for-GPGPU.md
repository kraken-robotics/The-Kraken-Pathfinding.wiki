# ClothoidesComputer.java

This function is called for `nbPoint` from 0 to 4.

`xUnitary` (resp. `yUnitary`) is the x (resp. y) element of the `trajectory` array in `ClothoidesComputer.java`

```C
void compute(int nbPoint, float[] xUnitary, float[] yUnitary, int tentacleSpeed, float tentacleSquaredRootSpeed, float tentacleInitialCurvature, bool tentaclePositive, bool tentacleBack, bool tentacleStop, float xRobot, float yRobot, float orientationRobot, float curvatureRobot, bool goingForwardRobot, float* xOutput, float* yOutput, float* orientationOutput, float* curvatureOutput, bool* goingForwardOutput)
{
  if(tentacleBack)
    orientationRobot += PI;

  if(tentacleBack || tentacleStop)
    curvatureRobot = tentacleInitialCurvature;

  *goingForwardOutput = tentacleBack != goingForwardRobot;
  if(tentacleSpeed == 0)
  {
    if(curvatureRobot == 0)
      getStraightTrajectory(nbPoint, orientation, yRobot, yRobot, xOutput, yOutput, orientationOutput, curvatureOutput);
    else
      getCircleTrajectory(nbPoint, curvature, orientation, xRobot, yRobot, xOutput, yOutput, orientationOutput, curvatureOutput);
  }
  else
  {
    float coeff = 1. / tentacleSquaredRootSpeed;
    float sDepart = curvatureRobot * coeff;
    if(tentacleSpeed < 0)
      sDepart = -sDepart;

    int pointDepart = (int) ((sDepart / 0.02) + 500 - 1 + 0.5);
    float orientationClotho = sDepart * sDepart;
    if(tentacleSpeed < 0)
      orientationClotho = -orientationClotho;
    float base = orientationRobot - orientationClothoDepart;
    float cos = cos(base);
    float sin = sin(base);
    sDepart += (nbPoint+1) * tentacleSquaredRootSpeed * 0.02;

    xOutput = (xUnitary[pointDepart + vitesse.squaredRootVitesse * (nbPoint + 1)] - xUnitary[pointDepart]) * coeff;
    yOutput = (yUnitary[pointDepart + vitesse.squaredRootVitesse * (nbPoint + 1)] - yUnitary[pointDepart]) * coeff;
    if(tentacleSpeed < 0)
      yOutput = -yOutput;
    float tmp = xOutput;
    xOutput = cos*xOutput - sin*yOutput + xRobot;
    yOutput = sin*tmp + cos*yOutput + yRobot;
    curvatureOutput = sDepart * tentacleSquaredRootSpeed;
    orientationOutput = sDepart * sDepart;
    if(tentacleSpeed < 0)
      orientationOutput = -orientationOutput;
    orientationOutput += base;
  }  
}
```

```C
void getCircleTrajectory(int nbPoint, float curvature, float orientation, float xPos, float yPos, float* xOutput, float* yOutput, float* orientationOutput, float* curvatureOutput)
{
  float radius = 1000. / curvature;
  float xDelta = cos(orientation + PI/2) * radius;
  float yDelta = sin(orientation + PI/2) * radius
  float xCenter = xRobot + xDelta;
  float yCenter = yRobot + yDelta;
  float angle = (nbPoint+1) * 0.02 * curvature;
  float cos = cos(angle);
  float sin = sin(angle);
  float tmp = xDelta;
  float xDelta = cos * xDelta - sin * yDelta;
  float yDelta = sin * tmp + cos * yDelta;
  *xOutput = xCentre - xDelta;
  *yOutput = yCentre - yDelta;
  *orientationOutput = orientation + angle;
  *curvatureOutput = curvature;
}
```

```C
void getStraightTrajectory(int nbPoint, float orientation, float xRobot, float yRobot, float* xOutput, float* yOutput, float* orientationOutput, float* curvatureOutput)
{
  float cos = cos(orientation);
  float sin = sin(orientation);
  float d = (nbPoint + 1) * 0.02;
  *xOutput = xRobot + d * cos;
  *yOutput = yRobot + d * sin;
  *curvatureOutput = 0;
  *orientationOutput = orientation;
}
```