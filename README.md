# Data-structure-practical-program-48class Solution {
  public:
    int findEquilibrium(vector<int> &arr) {
        int n = arr.size();
        
        long long totalSum = 0;
        for(int i = 0; i < n; i++)
            totalSum += arr[i];
        
        long long leftSum = 0;
        
        for(int i = 0; i < n; i++){
            totalSum -= arr[i]; // now totalSum = right sum
            
            if(leftSum == totalSum)
                return i;
            
            leftSum += arr[i];
        }
        
        return -1;
    }
};
