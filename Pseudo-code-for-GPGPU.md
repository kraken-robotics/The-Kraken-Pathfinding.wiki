# ClothoidesComputer.java

This function is called for `nbPoint` from 0 to 4.
`(xy)Clotho = trajectoire[pointDepart + vitesse.squaredRootVitesse * (i + 1)] - trajectoire[pointDepart]`

```
void compute(int nbPoint, float xClotho, float yClotho, double[] unitaryTrajectoryX, double[] unitaryTrajectoryY, int tentacleSpeed, float tentacleSquaredRootSpeed, float tentacleInitialCurvature, bool tentaclePositive, bool tentacleBack, bool tentacleStop, float xRobot, float yRobot, float orientationRobot, float curvatureRobot, bool goingForwardRobot, float* xOutput, float* yOutput, float* orientationOutput, float* curvatureOutput, bool* goingForwardOutput)
{
  if(tentacleBack)
    orientationRobot += PI;

  if(tentacleBack || tentacleStop)
    curvatureRobot = tentacleInitialCurvature;

  goingForwardOutput = tentacleBack != goingForwardRobot;
  if(tentacleSpeed == 0)
  {
    if(curvatureRobot == 0)
      getStraightTrajectory(…);
    else
      getCircleTrajectory(…);
  }
  else
  {
    float coeff = 1. / tentacleSquaredRootSpeed;
    float sDepart = curvatureRobot * coeff;
    if(tentacleSpeed < 0)
      sDepart = -sDepart;

    float orientationClotho = sDepart * sDepart;
    if(tentacleSpeed < 0)
      orientationClotho = -orientationClotho;
    float base = orientationRobot - orientationClothoDepart;
    float cos = cos(base);
    float sin = sin(base);
    sDepart += (nbPoint+1) * tentacleSquaredRootSpeed * 0.02;

    xOutput = xClotho * coeff;
    yOutput = yClotho * coeff;
    if(tentacleSpeed < 0)
      yOutput = -yOutput;
    float tmp = xOutput;
    xOutput = cos*xOutput - sin*yOutput + xRobot;
    yOutput = sin*tmp + cos*yOutput + yRobot;
    curvatureRobot = sDepart * tentacleSquaredRootSpeed;
    orientationRobot = sDepart * sDepart;
    if(tentacleSpeed < 0)
      orientationRobot = -orientationRobot;
    orientationRobot += base;
  }  
}
```