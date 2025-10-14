Taller: POO y modificadores de acceso 
en Python   
Autor: Nicolás Alexander Calderón García 

Instrucciones  
• Lee cada fragmento, ejecuta mentalmente el código y responde lo que se 
pide.  
• Recuerda: en Python no hay “modificadores” como en Java/C++; se usan  
convenciones:  
o Público: nombre  
o Protegido (convención): _nombre  
o Privado (name mangling): __nombre se convierte a 
_<Clase>__nombre  
• No edites el código salvo que la pregunta lo solicite.  
Parte A. Conceptos y lectura de código  

1) Selección múltiple  
Dada la clase:  
class A:  
x = 1  
_y = 2  
__z = 3  
a = A()  
¿Cuáles de los siguientes nombres existen como atributos accesibles directamente 
desde a?  
A) a.x  
B) a._y  
C) a.__z  #El name mangling lo modifica 
D) a._A__z 

2) Salida del programa  
class A:  
def __init__(self):  
self.__secret = 42  
a = A()  
print(hasattr(a, '__secret'), hasattr(a,'_A__secret')) 
¿Qué imprime?  
RTA: False True 

3) Verdadero/Falso (explica por qué)  
a) El prefijo _ impide el acceso desde fuera de la 
clase. 
Rta: Falso. En sí, no impide el acceso 
desde fuera de la clase, solo que es una convención 
que indica que debería ser para uso interno. 
b) El prefijo __ hace imposible acceder al atributo. 
Rta: Falso. No lo hace imposible, solo lo dificulta ya 
que lo renombra. 
c) El name mangling depende del nombre de la 
clase.  
Rta: Verdadero. Se renombra en base 
a cómo se llame la clase. 

4) Lectura de código  
class Base:  
def __init__(self):  
self._token = "abc"  
class Sub(Base):  
def reveal(self):  
return self._token  
print(Sub().reveal())  
¿Qué se imprime y por qué no hay error de acceso?  
Rta: Se imprime “abc”. No hay error de acceso porque, como se dijo en el anterior 
punto, el prefijo _ no protege realmente nada, solo indica que es para uso interno. 

5) Name mangling en herencia 
class Base:  
def __init__(self):  
self.__v = 1   
class Sub(Base):  
def __init__(self):  
super().__init__()  
self.__v = 2  
def show(self):  
return (self.__v, self._Base__v) 
print(Sub().show())  
¿Cuál es la salida?  
Rta: (2.1)  
#Usar “self.__v”  es válido ya que se usa en un método dentro de la clase. De ser por fuera de esta, haría 
falta llamarlo por el name mangling (s._Sub_v). 

6) Identifica el error  
class Caja:  
__slots__ = ('x',)  
c = Caja()  
c.x = 10  
c.y = 20  
¿Qué ocurre y por qué?  Rta: El error ocurre en “x.y = 20” ya que en __slots__ no 
contiene dentro de sus atributos listados a ‘y’, por ello es que y no existe y la asignación 
tira error.  

7) Rellenar espacios  
Completa para que b tenga un atributo “protegido por convención”.  
class B:  
def __init__(self):  
self._xd = 99  
Escribe el nombre correcto del atributo.  

8) Lectura de métodos “privados”  
class M:  
def __init__(self):  
self._state = 0  
def _step(self):  
self._state += 1  
return self._state  
def __tick(self):  
return self._step()  
m = M()  
Rta: self._xd 
print(hasattr(m, '_step'), hasattr(m, '__tick'), hasattr(m,  
'_M__tick'))  
¿Qué imprime y por qué?   
Rta: Imprime “True False True” porque “_step” está 
definido con un solo guion bajo, mientras que “__tick” lo está con doble y por ello se 
hace el name mangling, lo que hace que Python realice una manipulación de nombres 
y pase a existir como “_M__tick”. 

9) Acceso a atributos privados  
class S:  
def __init__(self):  
self.__data = [1, 2]  
def size(self):  
return len(self.__data)  
s = S()  
# Accede a __data (solo para comprobar), sin modificar el código de la  
clase: s._S__data 
# Escribe una línea que obtenga la lista usando name mangling y la  
imprima: print(s._S__data) 
Escribe la línea solicitada. 

10) Comprensión de dir y mangling  
class D:  
def __init__(self):  
self.__a = 1  
self._b = 2   
self.c = 3  
d = D()  
names = [n for n in dir(d) if 'a' in n]  
print(names) 
#La función dir () en Python es una herramienta integrada que puede devolver una lista con todos los 
atributos (incluidos propiedades y métodos) de un objeto específico. 
¿Cuál de estos nombres es más probable que aparezca en la lista: __a, _D__a 
o a?  Explica. Rta: dada la naturaleza de dir, es más probable que aparezca 
“_D__a” ya que “__a” es alterada por Python, por lo que no aparecera y “a” por 
sí sola tampoco. 
Parte B. Encapsulación con @property y validación  

11) Completar propiedad con validación  
#El decorador @property en Python convierte un método de clase en un atributo accesible, lo que 
permite que un método sea llamado sin necesidad de paréntesis () como si fuera una variable. 
Completa para que saldo nunca sea negativo.  
class Cuenta:  
def __init__(self, saldo):  
self._saldo = 0  
self.saldo = saldo  
@property  
def saldo(self):  
return self._saldo 
@saldo.setter  
def saldo(self, value):  
# Validar no-negativo  
if value<0: 
raise ValueError(“El saldo no puede ser negativo”) 
self._saldo=value 

12) Propiedad de solo lectura  
Convierte temperatura_f en un atributo de solo lectura que se calcula 
desde temperatura_c.  
class Termometro:  
def __init__(self, temperatura_c):  
self._c = float(temperatura_c)  
# Define aquí la propiedad temperatura_f: F = C*9/5 +32 
@property 
def temperatura_f(self): 
return self._c * 9/5 + 32 

13) Invariante con tipo  
Haz que nombre sea siempre str. Si asignan algo que no sea str, lanza TypeError.  
class Usuario:  
def __init__(self, nombre):  
self.nombre = nombre  
# Implementa property para nombre  
@property 
def nombre(self): 
return self._nombre 
@nombre.setter 
def nombre(self, value): 
if not isinstance(value, str): 
raise TypeError("nombre debe ser str") 
self._nombre = value 
isinstance(value, str): es una función que revisa si el valor es del tipo correcto (str = cadena de texto). 

14) Encapsulación de colección  
Expón una vista de solo lectura de una lista interna.  
class Registro:  
def __init__(self):  
self.__items = []  
def add(self, x):  
self.__items.append(x)  
# Crea una propiedad 'items' que retorne una tupla inmutable con 
el contenido 
def items(self): 
return tuple(self.__items) 
Una tupla en Python es una colección ordenada e inmutable de elementos que pueden ser de 
diferentes tipos de datos.  
Parte C. Diseño y refactor  

15) Refactor a encapsulación  
Refactoriza para evitar acceso directo al atributo y validar que velocidad sea entre 
0 y  200.  
class Motor:  
def __init__(self, velocidad):  
self.velocidad = velocidad # refactor aquí  
#Escribe la versión con @property.  
@property 
def velocidad(self) 
return self._velocidad 
@velocidad.setter 
def velocidad(self, value) 
if not(0<=value<=200): 
raise ValueError(“La velocidad debe estar entre 0 y 200”) 
self._velocidad=value 

16) Elección de convención  
Explica con tus palabras cuándo usarías _atributo frente a __atributo en una 
API pública de una librería.  
Rta: “_atributo” lo usaría cuando quisiera marcar algo como “interno” pero no 
bloquear nada, ya que solo es una convención. “a__atributo” lo usaría más para 
evitar choques de nombres en herencias y para implementar detalles internos. 

17) Detección de fuga de encapsulación  
¿Qué problema hay aquí?  
class Buffer:  
def __init__(self, data):  
self._data = list(data)  
def get_data(self):  
return self._data #se puede moidificar. 
#Propón una corrección. 
class Buffer: 
def __init__(self, data): 
self._data=list(data) 
def get_data(self): 
return tuple(self._data) #inmutable 

18) Diseño con herencia y mangling  
¿Dónde fallará esto y cómo lo arreglas?  
class A:  
def __init__(self):  
self.__x = 1 
class B(A):  
def get(self):  
return self.__x  
Solución: 
class A: 
def __init__(self): 
self._x=1 
class B(A): 
def get(self): 
return self._x 

19) Composición y fachada  
Completa para exponer solo un método seguro de un objeto interno.  
class _Repositorio:  
def __init__(self):  
self._datos = {}  
def guardar(self, k, v):  
self._datos[k] = v  
def _dump(self):  
return dict(self._datos)  
class Servicio:  
def __init__(self):  
self.__repo = _Repositorio()  
# Expón un método 'guardar' que delegue en el repositorio,  
# pero NO expongas _dump ni __repo. X| 
def guardar(self,k,v): 
self.__repo.guardar(k,v) 

20) Mini-kata  
Escribe una clase ContadorSeguro con:  
• atributo “protegido” _n  
• método inc() que suma 1  
inc() actualiza _n y llama a __log() que está definido como "privado" (se mangleará a 
_ContadorSeguro__log). 
• propiedad n de solo lectura  
• método “privado” __log() que imprima "tick" cuando se 
incrementa. 
Muestra un uso básico con dos incrementos y la lectura final. 
Rta:  
class ContadorSeguro: 
def __init__(self) 
self._n=0 
def inc(self): 
self._n+=1 
self.__log()  
@property 
def n(self): 
return self._n 
def __log(self): 
print(“tick”) 
