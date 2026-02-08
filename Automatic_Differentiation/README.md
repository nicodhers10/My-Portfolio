# autodiff: Automatic Differentiation Library

A modern implementation of forward and reverse mode automatic differentiation for gradient computation in machine learning and scientific computing applications.

## Installation

Install from PyPI:

```sh
pip install AutoDiff-jnrw
```

Alternatively, install directly from this repository:

```sh
git clone https://github.com/ndhers/My-Portfolio.git
cd My-Portfolio/Automatic_Differentiation
pip install .
```

## Testing

This project uses `pytest` for testing. To run the test suite:

```sh
pytest
```

To generate browsable coverage reports:

```sh
coverage run -m pytest
coverage html
```

## About the Project

This package implements automatic differentiation, a fundamental technique for computing exact derivatives in machine learning and scientific computing. The implementation supports:

- **Forward Mode**: Efficient for functions with few inputs and many outputs
- **Reverse Mode**: Efficient for functions with many inputs and few outputs (backpropagation)
- **Vector Mode**: Batch computation of Jacobian matrices

For complete documentation including mathematical background, API reference, and usage examples, see the [documentation](./docs/documentation.md).
