## Variables SET
La instrucción SET tiene varias formas de uso, dependiendo de la función para la cual va ser utilizado en el servidor de MySQL. Puede ser utilizado para la administración de la base de datos, también para el manejo de transacciones y para asignación de valores a variables.  

Con MySQL se puede almacenar un valor en una variable definida por el usuario en una sentencia y consultarlo más adelante en otra sentencia. Las variables de usuario se escriben como @var_name, donde el nombre de la variable consta de caracteres alfanuméricos. El nombre de una variable de usuario puede contener otros caracteres si lo cita como una cadena o un identificador (ejemplo, @'my-var').  

Las variables definidas por el usuario son específicas de la sesión. Una variable de usuario definida por un cliente no puede ser vista o utilizada por otros clientes. Los nombres de las variables de usuario no distinguen entre mayúsculas y minúsculas. Los nombres tienen una longitud máxima de 64 caracteres.  A las variables de usuario se les puede asignar un valor de un conjunto limitado de tipos de datos: integer, decimal, floating-point, binary or nonbinary string, también se les puede asignar un valor NULL. Si se selecciona el valor de una variable de usuario en un conjunto de resultados, se devuelve al cliente como una cadena. Si se refiere a una variable que no se ha inicializado, tiene un valor NULL y un tipo string.

`set @variable = "Esto es mi variable";`
`set @num1 = 2;`
`set @num2 = 4;`
`set @valor = True;`