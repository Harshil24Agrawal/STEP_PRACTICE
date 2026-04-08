
import java.util.*;

class week3andweek4problems {

    // ===================== PROBLEM 1 =====================
    static class Transaction {
        String id;
        double fee;
        String time;

        Transaction(String id, double fee, String time) {
            this.id = id;
            this.fee = fee;
            this.time = time;
        }
    }

    static void bubbleSortTransactions(ArrayList<Transaction> list) {
        int n = list.size();
        for (int i = 0; i < n - 1; i++) {
            boolean swapped = false;
            for (int j = 0; j < n - i - 1; j++) {
                if (list.get(j).fee > list.get(j + 1).fee) {
                    Transaction temp = list.get(j);
                    list.set(j, list.get(j + 1));
                    list.set(j + 1, temp);
                    swapped = true;
                }
            }
            if (!swapped) break;
        }
    }

    static void insertionSortTransactions(ArrayList<Transaction> list) {
        for (int i = 1; i < list.size(); i++) {
            Transaction key = list.get(i);
            int j = i - 1;

            while (j >= 0 &&
                    (list.get(j).fee > key.fee ||
                            (list.get(j).fee == key.fee &&
                                    list.get(j).time.compareTo(key.time) > 0))) {

                list.set(j + 1, list.get(j));
                j--;
            }
            list.set(j + 1, key);
        }
    }

    static void highFee(ArrayList<Transaction> list) {
        for (Transaction t : list) {
            if (t.fee > 50) {
                System.out.println(t.id + " " + t.fee);
            }
        }
    }

    // ===================== PROBLEM 2 =====================
    static class Client {
        String name;
        int risk;
        int balance;

        Client(String name, int risk, int balance) {
            this.name = name;
            this.risk = risk;
            this.balance = balance;
        }
    }

    static void bubbleSortClients(Client arr[]) {
        int n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - i - 1; j++) {
                if (arr[j].risk > arr[j + 1].risk) {
                    Client temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }
    }

    static void insertionSortClients(Client arr[]) {
        for (int i = 1; i < arr.length; i++) {
            Client key = arr[i];
            int j = i - 1;

            while (j >= 0 &&
                    (arr[j].risk < key.risk ||
                            (arr[j].risk == key.risk && arr[j].balance < key.balance))) {

                arr[j + 1] = arr[j];
                j--;
            }
            arr[j + 1] = key;
        }
    }

    // ===================== PROBLEM 3 =====================
    static void mergeSort(int arr[], int l, int r) {
        if (l < r) {
            int mid = (l + r) / 2;
            mergeSort(arr, l, mid);
            mergeSort(arr, mid + 1, r);
            merge(arr, l, mid, r);
        }
    }

    static void merge(int arr[], int l, int m, int r) {
        int n1 = m - l + 1;
        int n2 = r - m;

        int left[] = new int[n1];
        int right[] = new int[n2];

        for (int i = 0; i < n1; i++)
            left[i] = arr[l + i];
        for (int j = 0; j < n2; j++)
            right[j] = arr[m + 1 + j];

        int i = 0, j = 0, k = l;

        while (i < n1 && j < n2) {
            if (left[i] <= right[j])
                arr[k++] = left[i++];
            else
                arr[k++] = right[j++];
        }

        while (i < n1)
            arr[k++] = left[i++];

        while (j < n2)
            arr[k++] = right[j++];
    }

    static void quickSort(int arr[], int low, int high) {
        if (low < high) {
            int pi = partition(arr, low, high);
            quickSort(arr, low, pi - 1);
            quickSort(arr, pi + 1, high);
        }
    }

    static int partition(int arr[], int low, int high) {
        int pivot = arr[high];
        int i = low - 1;

        for (int j = low; j < high; j++) {
            if (arr[j] > pivot) { // DESC
                i++;
                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }

        int temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;

        return i + 1;
    }

    // ===================== PROBLEM 4 =====================
    static void mergeSortDouble(double arr[], int l, int r) {
        if (l < r) {
            int mid = (l + r) / 2;
            mergeSortDouble(arr, l, mid);
            mergeSortDouble(arr, mid + 1, r);
            mergeDouble(arr, l, mid, r);
        }
    }

    static void mergeDouble(double arr[], int l, int m, int r) {
        double temp[] = new double[r - l + 1];
        int i = l, j = m + 1, k = 0;

        while (i <= m && j <= r) {
            if (arr[i] <= arr[j])
                temp[k++] = arr[i++];
            else
                temp[k++] = arr[j++];
        }

        while (i <= m) temp[k++] = arr[i++];
        while (j <= r) temp[k++] = arr[j++];

        for (int x = 0; x < temp.length; x++)
            arr[l + x] = temp[x];
    }

    // ===================== PROBLEM 5 =====================
    static int linearSearch(String arr[], String key) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i].equals(key)) return i;
        }
        return -1;
    }

    static int binarySearch(String arr[], String key) {
        int low = 0, high = arr.length - 1;

        while (low <= high) {
            int mid = (low + high) / 2;

            if (arr[mid].equals(key)) return mid;
            else if (arr[mid].compareTo(key) < 0) low = mid + 1;
            else high = mid - 1;
        }
        return -1;
    }

    // ===================== PROBLEM 6 =====================
    static int floor(int arr[], int target) {
        int ans = -1;
        for (int x : arr) {
            if (x <= target) ans = x;
        }
        return ans;
    }

    static int ceiling(int arr[], int target) {
        for (int x : arr) {
            if (x >= target) return x;
        }
        return -1;
    }

    // ===================== MAIN =====================
    public static void main(String[] args) {

        // -------- Problem 1 --------
        ArrayList<Transaction> t = new ArrayList<>();
        t.add(new Transaction("id1", 10.5, "10:00"));
        t.add(new Transaction("id2", 25.0, "09:30"));
        t.add(new Transaction("id3", 5.0, "10:15"));

        bubbleSortTransactions(t);
        insertionSortTransactions(t);

        // -------- Problem 2 --------
        Client c[] = {
                new Client("A", 20, 1000),
                new Client("B", 50, 2000),
                new Client("C", 80, 1500)
        };

        bubbleSortClients(c);
        insertionSortClients(c);

        // -------- Problem 3 --------
        int arr[] = {500, 100, 300};
        mergeSort(arr, 0, arr.length - 1);
        quickSort(arr, 0, arr.length - 1);

        // -------- Problem 5 --------
        String logs[] = {"A", "B", "B", "C"};
        System.out.println(linearSearch(logs, "B"));
        System.out.println(binarySearch(logs, "B"));

        // -------- Problem 6 --------
        int risk[] = {10, 25, 50, 100};
        System.out.println("Floor: " + floor(risk, 30));
        System.out.println("Ceiling: " + ceiling(risk, 30));
    }
}
