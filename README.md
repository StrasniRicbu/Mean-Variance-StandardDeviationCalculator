# Mean-Variance-StandardDeviationCalculator

A Python project that calculates various statistical measures (mean, variance, standard deviation, max, min, sum) for a 3x3 matrix created from a 9-element array.

## Features

- Reshapes a 9-element array into a 3x3 matrix
- Calculates statistical measures along different axes:
  - **Mean**: Average values along rows, columns, and flattened matrix
  - **Variance**: Statistical variance along rows, columns, and flattened matrix
  - **Standard Deviation**: Standard deviation along rows, columns, and flattened matrix
  - **Max**: Maximum values along rows, columns, and flattened matrix
  - **Min**: Minimum values along rows, columns, and flattened matrix
  - **Sum**: Sum of values along rows, columns, and flattened matrix

## Requirements

- Python 3.x
- NumPy

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Mean-Variance-StandardDeviationCalculator.git
cd Mean-Variance-StandardDeviationCalculator
```

2. Install dependencies:
```bash
pip install numpy
```

## Usage

Run the main script:
```bash
python mean_var_std.py
```

The script will:
1. Create a 3x3 matrix from the array `[0,1,2,3,4,5,6,7,8]`
2. Calculate all statistical measures
3. Print the results

## Example Output

The function returns a dictionary with the following structure:
```python
{
    'mean': [column_means, row_means, overall_mean],
    'variance': [column_variances, row_variances, overall_variance],
    'standard deviation': [column_stds, row_stds, overall_std],
    'max': [column_maxs, row_maxs, overall_max],
    'min': [column_mins, row_mins, overall_min],
    'sum': [column_sums, row_sums, overall_sum]
}
```

## Matrix Structure

For the input array `[0,1,2,3,4,5,6,7,8]`, the 3x3 matrix is:
```
[[0, 1, 2],
 [3, 4, 5],
 [6, 7, 8]]
```

## License

This project is open source and available under the [MIT License](LICENSE).
