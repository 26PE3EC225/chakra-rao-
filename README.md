
#include <stdlib.h>

int *nums;
int *path;
int *used;
int **result;
int resultSize;
int n;

int compare(const void *a, const void *b) {
    int x = *(int *)a;
    int y = *(int *)b;

    if (x < y) return -1;
    if (x > y) return 1;
    return 0;
}

void backtrack(int depth) {
    if (depth == n) {
        result[resultSize] = (int *)malloc(n * sizeof(int));

        for (int i = 0; i < n; i++) {
            result[resultSize][i] = path[i];
        }

        resultSize++;
        return;
    }

    for (int i = 0; i < n; i++) {

        if (used[i])
            continue;

        if (i > 0 && nums[i] == nums[i - 1]
            && !used[i - 1])
            continue;

        used[i] = 1;
        path[depth] = nums[i];

        backtrack(depth + 1);

        used[i] = 0;
    }
}

int** permuteUnique(int* input, int numsSize,
                    int* returnSize,
                    int** returnColumnSizes) {

    n = numsSize;
    nums = input;
    resultSize = 0;

    int capacity = 1;

    for (int i = 1; i <= n; i++) {
        capacity *= i;
    }

    result = (int **)malloc(capacity * sizeof(int *));
    path = (int *)malloc(n * sizeof(int));
    used = (int *)calloc(n, sizeof(int));

    qsort(nums, n, sizeof(int), compare);

    backtrack(0);

    *returnSize = resultSize;

    *returnColumnSizes =
        (int *)malloc(resultSize * sizeof(int));

    for (int i = 0; i < resultSize; i++) {
        (*returnColumnSizes)[i] = n;
    }

    free(path);
    free(used);

    return result;
}
