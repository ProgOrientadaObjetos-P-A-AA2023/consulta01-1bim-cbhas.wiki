### **¿Qué es constructor en Python?**
- Los constructores son métodos especiales en Python que se utilizan para inicializar los objetos de una clase. Su función principal es asignar valores a los atributos de la clase cuando se crea una instancia de esa clase.

- En Python, el constructor se define usando el método __init__() dentro de la clase. Cuando se genera un objeto de la clase, automáticamente se llama al constructor para inicializar los atributos.

### **Tipos de constructores en Python**
- **Constructor por defecto:** Este constructor no toma ningún argumento adicional aparte de self, que representa al propio objeto. Se emplea para asignar valores predeterminados a los atributos de la clase.
- **Constructor parametrizado:** Este constructor permite al programador o usuario proporcionar argumentos adicionales al generar un objeto. El primer parámetro de este constructor siempre es self, seguido de los demás parámetros que el programador o usuario desea ingresar. Estos parámetros se emplean para asignar valores específicos a los atributos de la clase.

### **¿Cómo definir un constructor parametrizado en Python?**
- Para definir un constructor parametrizado en Python, debes utilizar el método __init__() dentro de la clase y proporcionar los parámetros adicionales que deseas recibir al generar un objeto. Aquí tienes un ejemplo de cómo definir un constructor parametrizado:
```
class MiClase:
    def __init__(self, parametro1, parametro2):
        self.atributo1 = parametro1
        self.atributo2 = parametro2
        # Resto del código de inicialización de la clase

# Crear un objeto utilizando el constructor parametrizado
objeto = MiClase(valor1, valor2)
```

**Bibliografía:**

     KeepCoding, R. (2022, 27 junio). Cómo definir un constructor en Python. KeepCoding Bootcamps. https://bit.ly/3McMje6

     Parzibyte. (2019). Clases y constructores en Python: programación orientada a objetos. Parzibyte’s blog. https://bit.ly/3Oh813p