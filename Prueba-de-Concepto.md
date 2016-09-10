#Welcome to the Universitate wiki!
La primer funcionalidad agregada fue la barra de búsqueda para poder filtrar los profesores según materias que enseñan o por nombre.

Añadimos el login/registration donde luego de unos días tuvimos una complicación en como estábamos nombrando a los usuarios registrados y a los usuarios "profesores" ya que por la gema utilizada para el login(devise) nombra por default user a todos, y como habíamos utilizado el mismo nombre cuando realizamos la búsqueda, decidimos cambiarlo por "teacher" y dejar user solamente para lo que genera devise.

En primera instancia, no hace falta estar registrado para buscar profesores, pero sí debe estarlo si desea ver el perfil del mismo.

Cuando te registras se crea solamente un "user", sin muchas funcionalidades por el momento, y te da la posibilidad de create un perfil como "profesor" donde debes añadir ciertos datos, y luego de eso vas a poder aparecer en la lista de profesores.