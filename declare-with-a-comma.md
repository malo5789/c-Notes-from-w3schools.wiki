To declare more than one variable of the same type, use a comma-separated list:

#include <iostream>
using namespace std;

int main() {
  int x = 5, y = 6, z = 50;  
  cout << x + y + z;
  return 0;
}
-- 
declare with 1 variable

#include <iostream>
using namespace std;

int main() {
  int x, y, z;
  x = y = z = 50;
  cout << x + y + z;
  return 0;
}