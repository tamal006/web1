# web1
help to become web developer
#include <stdio.h>
#include <math.h>

float f(float x)
{
    return x*x*x - x - 2;
}

void bisection(float a, float b, int itr)
{
    float c;
    int i;

    if (f(a) * f(b) >= 0)
    {
        printf("Invalid range\n");
        return;
    }

    printf("Itr\t a\t\t b\t\t c\t\t f(c)\n");

    for (i = 1; i <= itr; i++)
    {
        c = (a + b) / 2;

        printf("%d\t %.4f\t %.4f\t %.4f\t %.4f\n",
               i, a, b, c, f(c));

        if (fabs(f(c)) < 0.0001)
        {
            printf("\nRoot = %.4f\n", c);
            return;
        }

        if (f(a) * f(c) < 0)
            b = c;
        else
            a = c;
    }

    printf("\nApproximate Root = %.4f\n", c);
}

int main()
{
    float a, b;
    int itr;

    printf("Enter the interval (a b): ");
    scanf("%f %f", &a, &b);

    printf("Enter maximum number of iterations: ");
    scanf("%d", &itr);

    bisection(a, b, itr);

    return 0;
}