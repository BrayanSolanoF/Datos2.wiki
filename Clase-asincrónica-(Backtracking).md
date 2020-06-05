Backtracking
***

* Ejercicio de la mochila, el cual se utiliza para hacer combinaciones, donde se deben meter elementos en una mochila con un peso máximo, estos elementos tienen un peso y un beneficio definido.
* Se debe obtener la mejor combinación que más beneficio nos dé y que no sobrepase el peso de la mochila. 

Se desarrolla el problema mediante tres métodos:
***


**1.Recursividad**

_Enfoque:_ una solución simple es considerar todos los subconjuntos de elementos y calcular el peso total y el valor de todos los subconjuntos. Considere los únicos subconjuntos cuyo peso total es menor que W. De todos estos subconjuntos, elija el subconjunto de valores máximos. 

_Estructura optima:_ Para tener en cuenta todos los subconjuntos de elementos, puede haber dos casos para cada elemento. 

* Case 1: el elemento se incluye en el subconjunto óptimo. 
* Case 2: El elemento no se incluye en el conjunto óptimo. 

Por lo tanto, el valor máximo que se puede obtener de 'n' elementos es el máximo de los dos valores siguientes. 

* Valor máximo obtenido por los elementos n-1 y el peso W (excluyendo el enésimo elemento). 
* Valor del enésimo elemento más el valor máximo obtenido por los elementos n-1 y W menos el peso del enésimo elemento (incluido el enésimo elemento).



_Código ejemplo:_


/* A Naive recursive implementation of 
0-1 Knapsack problem */
#include <bits/stdc++.h> 
using namespace std; 

// A utility function that returns 
// maximum of two integers 
int max(int a, int b) { return (a > b) ? a : b; } 

// Returns the maximum value that 
// can be put in a knapsack of capacity W 
int knapSack(int W, int wt[], int val[], int n) 
{ 

	// Base Case 
	if (n == 0 || W == 0) 
		return 0; 

	// If weight of the nth item is more 
	// than Knapsack capacity W, then 
	// this item cannot be included 
	// in the optimal solution 
	if (wt[n - 1] > W) 
		return knapSack(W, wt, val, n - 1); 

	// Return the maximum of two cases: 
	// (1) nth item included 
	// (2) not included 
	else
		return max( 
			val[n - 1] + knapSack(W - wt[n - 1], 
									wt, val, n - 1), 
			knapSack(W, wt, val, n - 1)); 
} 

// Driver code 
int main() 
{ 
	int val[] = { 60, 100, 120 }; 
	int wt[] = { 10, 20, 30 }; 
	int W = 50; 
	int n = sizeof(val) / sizeof(val[0]); 
	cout << knapSack(W, wt, val, n); 
	return 0; 
} 

**Output**

220


**2.Dynamic Programming(DP) problems**


_Enfoque:_ En la programación dinámica trabajaremos considerando los mismos casos que se mencionan en el enfoque recursivo. En una tabla DP[][] vamos a considerar todos los pesos posibles de '1' a 'W' como las columnas y pesos que se pueden mantener como las filas. 
El estado DP[i][j] denotará el valor máximo de 'j-weight' teniendo en cuenta todos los valores de '1 a ith'. Así que si consideramos 'wi' (weight in ‘ith’ row) podemos rellenarlo en todas las columnas que tienen ‘weight values > wi’. Ahora pueden tener lugar dos posibilidades:

* Rellene 'wi' en la columna dada. 
* No rellene 'wi' en la columna dada.

Ahora tenemos que tomar un máximo de estas dos posibilidades, formalmente si no llenamos el peso 'ith' en la columna 'jth', entonces el estado DP[i][j] será el mismo que DP[i-1][j] pero si llenamos el peso, DP[i][j] será igual al valor de 'wi' valor de la columna que pesa 'j-wi' en la fila anterior. Así que tomamos el máximo de estas dos posibilidades para llenar el estado actual.


_Código ejemplo: _

// A Dynamic Programming based 
// solution for 0-1 Knapsack problem 
#include <stdio.h> 

// A utility function that returns 
// maximum of two integers 
int max(int a, int b) 
{ 
	return (a > b) ? a : b; 
} 

// Returns the maximum value that 
// can be put in a knapsack of capacity W 
int knapSack(int W, int wt[], int val[], int n) 
{ 
	int i, w; 
	int K[n + 1][W + 1]; 

	// Build table K[][] in bottom up manner 
	for (i = 0; i <= n; i++) { 
		for (w = 0; w <= W; w++) { 
			if (i == 0 || w == 0) 
				K[i][w] = 0; 
			else if (wt[i - 1] <= w) 
				K[i][w] = max( 
					val[i - 1] + K[i - 1][w - wt[i - 1]], 
					K[i - 1][w]); 
			else
				K[i][w] = K[i - 1][w]; 
		} 
	} 

	return K[n][W]; 
} 

int main() 
{ 
	int val[] = { 60, 100, 120 }; 
	int wt[] = { 10, 20, 30 }; 
	int W = 50; 
	int n = sizeof(val) / sizeof(val[0]); 
	printf("%d", knapSack(W, wt, val, n)); 
	return 0; 
} 

**Output**
220


**3.Técnica de Memorización**

_Enfoque:_ Este método es básicamente una extensión del enfoque recursivo para que podamos superar el problema del cálculo de casos redundantes y, por lo tanto, una mayor complejidad. Podemos resolver este problema simplemente creando una matriz 2D que puede almacenar un estado determinado (n, w) si lo obtenemos la primera vez. Ahora, si nos encontramos con el mismo estado (n, w) de nuevo en lugar de calcularlo en complejidad exponencial, podemos devolver directamente su resultado almacenado en la tabla en tiempo constante.

_Código ejemplo:_

// Here is the top-down approach of 
// dynamic programming 
#include <bits/stdc++.h> 
using namespace std; 

// Returns the value of maximum profit 
int knapSackRec(int W, int wt[], int val[], 
				int i, int** dp) 
{ 
	// base condition 
	if (i < 0) 
		return 0; 
	if (dp[i][W] != -1) 
		return dp[i][W]; 

	if (wt[i] > W) { 

		// Store the value of function call 
		// stack in table before return 
		dp[i][W] = knapSackRec( 
W, wt, val, i - 1, dp); 
		return dp[i][W]; 
	} 
	else { 

		// Store value in a table before return 
		dp[i][W] = max( 
			val[i] + knapSackRec( 
						W - wt[i], wt, val, i - 1, dp), 
			knapSackRec(W, wt, val, i - 1, dp)); 

		// Return value of table after storing 
		return dp[i][W]; 
	} 
} 

int knapSack(int W, int wt[], int val[], int n) 
{ 
	// double pointer to declare the 
// table dynamically 
	int** dp; 
	dp = new int*[n]; 

	// loop to create the table dynamically 
	for (int i = 0; i < n; i++) 
		dp[i] = new int[W + 1]; 

	// loop to initially filled the 
// table with -1 
	for (int i = 0; i < n; i++) 
		for (int j = 0; j < W + 1; j++) 
			dp[i][j] = -1; 
	return knapSackRec(W, wt, val, n - 1, dp); 
} 

int main() 
{ 
	int val[] = { 10, 20, 30 }; 
	int wt[] = { 1, 1, 1 }; 
	int W = 2; 
	int n = sizeof(val) / sizeof(val[0]); 
	cout << knapSack(W, wt, val, n); 
	return 0; 
} 

**Output**

50
