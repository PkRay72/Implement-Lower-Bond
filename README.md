# Implement-Lower-Bond

class Solution {
    int lowerBound(int[] arr, int target) {
        int low = 0;
        int high = arr.length - 1;
        int ans = arr.length; // Default answer if no element >= target

        while (low <= high) {
            int mid = low + (high - low) / 2; // Prevents potential integer overflow

            if (arr[mid] >= target) {
                ans = mid;      // Found a candidate index, check left half for smaller index
                high = mid - 1;
            } else {
                low = mid + 1;  // Element is smaller than target, look right
            }
        }

        return ans;
    }
}
