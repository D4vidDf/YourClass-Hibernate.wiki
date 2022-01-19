# E/R
El diseño planteado ha sido elaborado teniendo en cuenta que el Centro de estudio quiere manejar la información de los alumnos, asignaturas y profesores. Cada profesor pertenece a un departamento del centro del cual tendremos un código identificador para cada uno de los departamentos.

Al mismo tiempo, el centro quiere saber qué alumno tiene que asignatura con qué profesor con cada curso que el alumno esté matriculado.

Por esto se decidió crear una ternaria de la cual creamos la tabla imparten

![](https://yourclass.d4viddf.com/assets/img/68747470733a2f2f66696c65732e636174626f782e6d6f652f6966796d6a712e6a7067.jpeg?h=ef7b2fa517470e1eaba4de6b98dfc347)

# Modelo relacional
A continuación se muestra el modelo relacional con los datos de cada tabla:

![](https://photos.app.goo.gl/KaFdDbDAN3REk4xX7)

# ¿Es el mismo diseño que en la práctica de JDBC? ¿Sí? ¿No? ¿Por qué?

El diseño sigue siendo el mismo, ya que lo único que se llega a cambiar es la forma en que se trabaja con la base de datos. Al usar hibernate no tenemos que hacer las conversiones de los datos a objetos si no que el framework ya lo hace por nosotros mismos facilitando el trabajo.