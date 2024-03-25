Semana 12

### Modelo Conceptual

![image](https://github.com/jngm8/torneos-front/assets/68575075/257c7e03-0031-4209-8621-cb43e0fcede8)

### Glosario

| Término    | Definición | Asociaciones |
|------------|-------------|--------------|
| TournamentEntity   | Representa los torneos que son creados por los organizadores y donde los deportistas (UserEntity) se inscriben. | Un torneo tiene una relación de composición con los organizadores pues sin un organizador los torneos no existirían. Además, un torneo al tener un único organizador es una relación @ManyToOne con OrganizerEntity.
| UserEntity | Representa los atletas que se pueden inscribir a torneos (TournamentEntity) | Los usuarios tienen una relación @ManyToMany con los torneos (TournamentEntity) pues los usuarios se pueden inscribir a varios torneos, y estos torneos pueden tener muchos atletas
| OrganizerEntity | Representa los organizadores de los torneos (TournamentEntity) y además tienen varios roles (RoleEntity) dentro de la plataforma para tener acceso a diversas funcionalidades adicionales | Los organizadores tienen una relación con los torneos @OneToMany pues un organizador puede organizar varios torneos y ese torneo le pertencece y es organizado por ese unico organizador
| RoleEntity| Representa los roles disponibles dentro de la plataforma para los organizadores (OrganizerEntity) | Estos roles tiene una relación con los organizadores (OrganizerEntity) de @ManyToMany pues los organizadores dependiendo de las funcionalidades otorgadas que tengan pueden tener uno o varios roles y estos roles a su vez pueden tener pueden pertenecer o ser usados por varios organizadores
| TournamentEntity_UserEntity | Clase terciaria para hacer la relación muchos a muchos entre los usuarios deportistas (UserEntity) y los torneos (TournamentEntity) | Esta clase se crea para hacer la relación @ManyToMany entre los torneos y los deportistas. Se hace una relación @ManyToOne con los torneos (TournamentEntity) para decir que un torneo tiene muchos usuarios, y lo mismo con los usuarios (UserEntity) pues un usuario puede participar en muchos torneos.


* Llenar la tabla con la asignación de asociaciones para cada integrante

