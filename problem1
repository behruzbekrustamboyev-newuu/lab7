#include <iostream>
using namespace std;

int product(int a, int b)
{
    if (b == 0)
        return 0;

    if (b < 0)
        return -product(a, -b);

    return a + product(a, b - 1);
}

int main() {
    int result = product(3, 4);
    cout << result << endl;
    return 0;
}
