# Hola, Senõrita!
First Principles is an interactive module where the user can freely tinker with different types of graphs and their derivatives, such as the three periodic functions, the quadratic parabola, the cubic function, the square root function, both logarithm, and natural logarithm graphs, etc. Feel free to make any contributions in the future major updates! We will be trying to keep everything up-to-date here as well.

# How First Principles Calculate the Derivative
First Principles uses the [three-point method](https://www.youtube.com/watch?v=2OE8ECVNLKo) in order to accurately predict the instantaneous rate of change of the given function. All derivative graphs are affected by the transformations that have been made to the original function and are bound to a certain limit where the graph does not endlessly approach positive or negative infinity.

```c#
public void ComputeGraph(FunctionType functionType, float transA, float transK, float transC, float transD, int power, int baseN)
    {
        Vector2Int gridOrigin = lineRenderer.gridSize / 2;

        for (float i = xStart; i <= xEnd; i += step)
        {
            float xValue = i;
            float yValue = 0;

            float dyValue = 0;

            // Power of N Function
            if (functionType == FunctionType.Power)
            {
                yValue = transA * (float)(Mathf.Pow(transK * (xValue - transD), power) + transC);

                // Differentiate numerically using the centred three-point method
                dyValue = ((transA * (float)(Mathf.Pow(transK * ((xValue + hValue) - transD), power) + transC)) - (transA * (float)(Mathf.Pow(transK * ((xValue - hValue) - transD), power) + transC))) / (hValue * 2);
            }
            // Absolute Value Function
            else if (functionType == FunctionType.Absolute)
            {
                yValue = transA * (float)(Mathf.Abs(transK * (xValue - transD)) + transC);

                // Differentiate numerically using the centred three-point method
                dyValue = ((transA * (float)(Mathf.Abs(transK * ((xValue + hValue) - transD)) + transC)) - (transA * (float)(Mathf.Abs(transK * ((xValue - hValue) - transD)) + transC))) / (hValue * 2);
            }
            // Exponential Function
            else if (functionType == FunctionType.Exponential)
            {
                yValue = transA * (float)(Mathf.Pow(transK * baseN, (xValue - transD)) + transC);

                // Differentiate numerically using the centred three-point method
                dyValue = ((transA * (float)(Mathf.Pow(transK * baseN, ((xValue + hValue) - transD)) + transC)) - (transA * (float)(Mathf.Pow(transK * baseN, ((xValue - hValue) - transD)) + transC))) / (hValue * 2);
            }
            // Square Root Function
            else if (functionType == FunctionType.SquareRoot)
            {
                yValue = transA * (float)(Mathf.Sqrt(transK * (xValue - transD)) + transC);

                // Differentiate numerically using the centred three-point method
                dyValue = ((transA * (float)(Mathf.Sqrt(transK * ((xValue + hValue) - transD)) + transC)) - (transA * (float)(Mathf.Sqrt(transK * ((xValue - hValue) - transD)) + transC))) / (hValue * 2);
            }

            else if (functionType == FunctionType.Sine)
            {
                yValue = transA * (float)(Mathf.Sin(transK * (xValue - transD)) + transC);

                // Differentiate numerically using the centred three-point method
                dyValue = transA * (float)(Mathf.Cos(transK * (xValue - transD)) + transC);
            }
            else if (functionType == FunctionType.Cosine)
            {
                yValue = transA * (float)(Mathf.Cos(transK * (xValue - transD)) + transC);

                // Differentiate numerically using the centred three-point method
                dyValue = transA * (float)(Mathf.Sin(transK * (xValue - transD)) + transC);
            }
            // Add the coordinates to the array
            this.points.Add(new Vector2(xValue + gridOrigin.x, yValue + gridOrigin.y));

            // Get the differentiated coordinates to another array
            this.dPoints.Add(new Vector2(xValue + gridOrigin.x, dyValue + gridOrigin.y));
        }
    }
}

public enum FunctionType
{
    Power, Absolute, Exponential, SquareRoot, Sine, Cosine
}

/* 

:: Numerical Differentiation Explanation ::

You can't calculate the exact derivative of a function using a computer program (unless you're doing symbolic math... but that's another, way more complicated, topic).

There are several approaches to computing a numerical derivative of a function. The simplest is the centered three-point method:

Take a small number h
Evaluate  [f(x+h) - f(x-h)] / 2h 
Voilà, an approximation of f'(x), with only two function evaluations
Another approach is the centered five-point method:

Take a small number h
Evaluate [f(x-2h) - 8f(x-h) + 8f(x+h) - f(x+2h)] / 12h
Voilà, a better approximation of f'(x), but it requires more function evaluations

In this program, we use the relatively simpler approach 'the three-point method.'

*/
```
