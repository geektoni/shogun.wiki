# Progress Bar (Developer Guide)

## Summary

This is guide to show you some ways to use the new progress bar, which had replaced the old `SG_PROGRESS()`. The progress bar is composed of a single header file, which can be easily included wherever it is needed. Here I won't discuss the implementation details, but I will rather show you some usage examples which can be useful to apply it on Shogun's algorithm.

Here I will show the method definition, which shows all the available parameters which can be specified. Most of them are already defaulted to some prefixed value, but the users can customize them to match their needs.

```c++
template <typename T>
inline PRange<T> progress(
    Range<T> range, const SGIO& io, std::string prefix = "PROGRESS: ",
    SG_PRG_MODE mode = UTF8,
    std::function<bool()> condition = []() { return true; })
{
	return PRange<T>(range, io, prefix, mode, condition);
}
```

## Examples

### Basic usage
