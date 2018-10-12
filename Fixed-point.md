```cpp
#include <fmt/format.h>

int main() {
	const uint16_t a = (32 << 8) | 0;
	const uint16_t b = (0 << 8) | (0x80);
	const uint16_t c = (0 << 8) | (0x20);

	fmt::print(
		"{}, {}\n",
		(a * b) >> 16,
		(a * c) >> 16
	);
}
```