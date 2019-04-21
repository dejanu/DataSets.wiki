### Numpy Arrays

* Are **ndarray** objects created using **np.array()** function:

```python
#create ndarrays
np.array([1,2,3])
np.array([[1,2,3],[4,5,6]])
```
* Numpy arrays refer to dimensions as axes and the number of axes(dimension) is the RANK of the ndarray:

```python
matrix = np.array([[1,2,3],[4,5,6]])

# Rank (no of rows) is 2
matrix.ndim

# Shape (no of rows and columns) is 2,4
matrix.shape

# Size (no of elements)8
matrix.size
