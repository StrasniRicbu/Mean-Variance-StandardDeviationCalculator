import numpy as np


def main():
    # a = np.array([0,1,2,3,4,5,6,7,8])
    inputList  = input("Enter a list of numbers separated by spaces: ")
    b = calculate(inputList)
    print("Ovo stampam: ", b)

def calculate(a):

    lista = a.split()
    print("Lista: ", lista)
    try:
        # Convert strings to integers
        lista = [int(x) for x in lista]
        lista = np.array(lista)
    except ValueError:
        print("Invalid input. Please enter a list of numbers separated by spaces.")
        return None

    matrix = np.reshape(lista, (3,3))
    

    mean = np.mean(lista)
    var = np.var(lista)
    std = np.std(lista)
    max = np.max(lista)
    min = np.min(lista)
    sum = np.sum(lista)

    calculations = {
        'mean': [
            np.mean(matrix, axis=0).tolist(),  # Mean along axis 0 (columns)
            np.mean(matrix, axis=1).tolist(),  # Mean along axis 1 (rows)
            np.mean(matrix.flatten()).tolist() # Mean of flattened matrix
        ],
        'variance': [
            np.var(matrix, axis=0).tolist(),  # Variance along axis 0 (columns)
            np.var(matrix, axis=1).tolist(),  # Variance along axis 1 (rows)
            np.var(matrix.flatten()).tolist() # Variance of flattened matrix
        ],
        'standard deviation': [
            np.std(matrix, axis=0).tolist(),  # Standard deviation along axis 0 (columns)
            np.std(matrix, axis=1).tolist(),  # Standard deviation along axis 1 (rows)
            np.std(matrix.flatten()).tolist() # Standard deviation of flattened matrix
        ],
        'max': [
            np.max(matrix, axis=0).tolist(),  # Max along axis 0 (columns)
            np.max(matrix, axis=1).tolist(),  # Max along axis 1 (rows)
            np.max(matrix.flatten()).tolist() # Max of flattened matrix
        ],
        'min': [
            np.min(matrix, axis=0).tolist(),  # Min along axis 0 (columns)
            np.min(matrix, axis=1).tolist(),  # Min along axis 1 (rows)
            np.min(matrix.flatten()).tolist() # Min of flattened matrix
        ],
        'sum': [
            np.sum(matrix, axis=0).tolist(),  # Sum along axis 0 (columns)
            np.sum(matrix, axis=1).tolist(),  # Sum along axis 1 (rows)
            np.sum(matrix.flatten()).tolist() # Sum of flattened matrix
        ]
    }


    return  calculations
    
    #mean, var, std, max, min, sum


if __name__ == "__main__":
    main()
