# Busqueda-Lineal
#Búsqueda lineal de la posición de un elemento
def busqueda_lineal(lista, objetivo):
    
    "Busca un elemento en la lista y devuelve su índice, o -1 si no existe."
    for i in range(len(lista)):
        if lista[i] == objetivo:
            return i
    return -1

if __name__ == "__main__":
    cantidad = int(input("Ingresa la cantidad de elementos: "))
    numeros = []

    for i in range(cantidad):
        num = int(input(f"Ingresa el número {i + 1}: "))
        numeros.append(num)

    objetivo = int(input("Ingresa el número a buscar: "))
    posicion = busqueda_lineal(numeros, objetivo)

    print("Lista de números:", numeros)
    if posicion != -1:
        print(f"El número {objetivo} se encuentra en la posición {posicion}.")
    else:
        print(f"El número {objetivo} no está en la lista.")

