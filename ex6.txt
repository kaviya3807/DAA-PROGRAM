import java.util.Scanner;
public class FloydWarshall {
    static final int INF = 99999;
    public static void floydWarshall(int[][] D, int n) {
        for (int k = 0; k < n; k++) {
            System.out.println("\n--- vertex " + k + " ---");
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {

                    if (D[i][k] != INF && D[k][j] != INF &&
                        D[i][k] + D[k][j] < D[i][j]) {
                        D[i][j] = D[i][k] + D[k][j];
                    }
                }
            }
            printMatrix(D, n);
        }
    }

    public static void printMatrix(int[][] D, int n) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (D[i][j] == INF)
                    System.out.print("INF ");
                else
                    System.out.print(D[i][j] + " ");
            }
            System.out.println();
        }
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter number of vertices: ");
        int n = sc.nextInt();
        int[][] W = new int[n][n];
        System.out.println("Enter the weight matrix:");
        System.out.println("(Use 99999 for INF)");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                W[i][j] = sc.nextInt();
            }
        }

        floydWarshall(W, n);
    }
}
