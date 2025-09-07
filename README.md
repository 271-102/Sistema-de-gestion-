# Sistema-de-gestion-
casandra
# Clase Libro
class Libro:
    def __init__(self, titulo, autor, categoria, isbn):
        # Uso de tupla para guardar título y autor porque son inmutables
        self.info = (titulo, autor)
        self.categoria = categoria
        self.isbn = isbn
    
    def __str__(self):
        return f"{self.info[0]} de {self.info[1]} | Categoría: {self.categoria} | ISBN: {self.isbn}"


# Clase Usuario
class Usuario:
    def __init__(self, nombre, user_id):
        self.nombre = nombre
        self.user_id = user_id
        self.libros_prestados = []  # Lista de libros que el usuario tiene
    
    def prestar_libro(self, libro):
        self.libros_prestados.append(libro)
    
    def devolver_libro(self, isbn):
        for libro in self.libros_prestados:
            if libro.isbn == isbn:
                self.libros_prestados.remove(libro)
                return libro
        return None
    
    def listar_libros(self):
        if not self.libros_prestados:
            return f"{self.nombre} no tiene libros prestados."
        return "\n".join([str(libro) for libro in self.libros_prestados])
    
    def __str__(self):
        return f"Usuario: {self.nombre} | ID: {self.user_id}"


# Clase Biblioteca
class Biblioteca:
    def __init__(self):
        self.libros = {}          # Diccionario: ISBN -> Libro
        self.usuarios = {}        # Diccionario: ID -> Usuario
        self.ids_unicos = set()   # Conjunto para asegurar IDs únicos
    
    # Añadir libro
    def agregar_libro(self, libro):
        if libro.isbn not in self.libros:
            self.libros[libro.isbn] = libro
            print(f"Libro agregado: {libro}")
        else:
            print("Este libro ya existe en la biblioteca.")
    
    # Quitar libro
    def quitar_libro(self, isbn):
        if isbn in self.libros:
            eliminado = self.libros.pop(isbn)
            print(f"Libro eliminado: {eliminado}")
        else:
            print("El libro no existe en la biblioteca.")
    
    # Registrar usuario
    def registrar_usuario(self, usuario):
        if usuario.user_id not in self.ids_unicos:
            self.usuarios[usuario.user_id] = usuario
            self.ids_unicos.add(usuario.user_id)
            print(f"Usuario registrado: {usuario}")
        else:
            print("El ID ya está registrado.")
    
    # Dar de baja usuario
    def eliminar_usuario(self, user_id):
        if user_id in self.usuarios:
            eliminado = self.usuarios.pop(user_id)
            self.ids_unicos.remove(user_id)
            print(f"Usuario eliminado: {eliminado}")
        else:
            print("El usuario no existe.")
    
    # Prestar libro
    def prestar_libro(self, isbn, user_id):
        if isbn in self.libros and user_id in self.usuarios:
            libro = self.libros.pop(isbn)  # Lo saco de la biblioteca
            self.usuarios[user_id].prestar_libro(libro)
            print(f"Libro prestado: {libro} -> {self.usuarios[user_id].nombre}")
        else:
            print("No se pudo realizar el préstamo (usuario o libro no encontrado).")
    
    # Devolver libro
    def devolver_libro(self, isbn, user_id):
        if user_id in self.usuarios:
            libro = self.usuarios[user_id].devolver_libro(isbn)
            if libro:
                self.libros[isbn] = libro  # Lo regreso a la biblioteca
                print(f"Libro devuelto: {libro} <- {self.usuarios[user_id].nombre}")
            else:
                print("El usuario no tenía ese libro.")
        else:
            print("Usuario no encontrado.")
    
    # Buscar libros por título, autor o categoría
    def buscar_libros(self, clave):
        resultados = []
        for libro in self.libros.values():
            if clave.lower() in libro.info[0].lower() or clave.lower() in libro.info[1].lower() or clave.lower() in libro.categoria.lower():
                resultados.append(libro)
        return resultados if resultados else "No se encontraron libros."
    
    # Listar libros de un usuario
    def listar_libros_usuario(self, user_id):
        if user_id in self.usuarios:
            return self.usuarios[user_id].listar_libros()
        else:
            return "Usuario no encontrado."
