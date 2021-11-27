# Telas Figma do Projeto:
![MainActivity](https://github.com/pinhobrunodev/Projeto-Mario-Mobile/blob/master/wiki_images/MainActivity.jpg)
![MainActivity2](https://github.com/pinhobrunodev/Projeto-Mario-Mobile/blob/master/wiki_images/MainActivity2.png)

## Figma do projeto: (https://www.figma.com/file/W1ODZNA05S7nNyJjDglrwm/SeuGIT?node-id=0%3A1)


# 📌 Model

## *USUARIO*: Entidade que receberá os seguintes atributos: 
- Long usuarioId
- Long usuarioId
- Long usuarioId
- Long usuarioId


### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/model/Usuario.java

### Salvando um gênero.

- INPUT

json
{
    "title":"Teste"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste"
}


<hr></hr>

## *PUT*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/gender/update/1

### Atualizando um gênero.

*OBS*: 

  - Para ocorrer a atualização de um gênero é necessário que informe o id do mesmo. 

- INPUT

json
{
    "title":"Teste123"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste123"
}

<hr></hr>

## *DELETE*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/gender/delete/1

### Deletando um gênero.

 *OBS*: 

  - Para ocorrer remoção de um gênero é necessário que informe o id do mesmo. 
  - Não há retorno.


<hr></hr>

## *GET*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/gender/find-all

### Listando todos os gêneros.

- OUTPUT

json
[
    {
        "id": 1,
        "title": "Teste"
    },
    {
        "id": 2,
        "title": "Teste123"
    }
]


<hr></hr>

## *GET*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/gender/paged-search?page=0&size=5&sort=title,ASC

### Busca paginada dos gêneros de forma ascendente ,começando na  página 0 e listando  5 items por paǵina.

*OBS*: 

  - Parâmetros necessários para ocorrer a paginação: *size,page,sort*
  
  
  - OUTPUT
  
 
json
{
"content": [
        {
            "id": 1,
            "title": "Teste"
        },
        {
            "id": 2,
            "title": "Teste123"
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "pageNumber": 0,
        "pageSize": 5,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 2,
    "first": true,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 2,
    "empty": false

}

<hr></hr>

## *GET*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/gender/find-by-id/1

### Encontrando um gênero através do id.

*OBS*: 

  - Para realizar a busca de um gênero específico é necessário que informe o id do mesmo.
  
  - OUTPUT
  
  
json
{
    
        "id": 1,
        "title": "Teste"
    
}


<hr></hr>

## *GET*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/gender/find-by-title/teste

### Encontrando um gênero através do seu nome.

*OBS*: 

  - Para realizar a busca de um gênero específico é necessário que informe o nome do mesmo.
  - Quando realizar a busca, a primeira letra do nome informado já vai está setada como maiúscula.
  
   - OUTPUT
   
json
{
    
        "id": 1,
        "title": "Teste"
    
}

<hr></hr>

# 📌 BD

 
## *POST*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/save

### Salvando uma sexual orientation.

- INPUT

json
{
    "title":"Teste"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste"
}


<hr></hr>

## *PUT*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/update/1

### Atualizando uma sexual orientation.

*OBS*: 

  - Para ocorrer a atualização de uma sexual orientation é necessário que informe o id do mesmo. 

- INPUT

json
{
    "title":"Teste123"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste123"
}

<hr></hr>

## *DELETE*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/delete/1

### Deletando uma sexual orientation.

 *OBS*: 

  - Para ocorrer remoção de  uma sexual orientation é necessário que informe o id do mesmo. 
  - Não há retorno.


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-all

### Listando todos os orientations.

- OUTPUT

json
[
    {
        "id": 1,
        "title": "Teste"
    },
    {
        "id": 2,
        "title": "Teste123"
    }
]


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/paged-search?page=0&size=5&sort=title,ASC

### Busca paginada das sexual orientation de forma ascendente ,começando na  página 0 e listando  5 items por paǵina.

*OBS*: 

  - Parâmetros necessários para ocorrer a paginação: *size,page,sort*
  
  
  - OUTPUT
  
 
json
{
"content": [
        {
            "id": 1,
            "title": "Teste"
        },
        {
            "id": 2,
            "title": "Teste123"
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "pageNumber": 0,
        "pageSize": 5,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 2,
    "first": true,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 2,
    "empty": false

}

<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-id/1

### Encontrando uma sexual orientation através do id.

*OBS*: 

  - Para realizar a busca de uma sexual orientation específica é necessário que informe o id do mesmo.
  
  - OUTPUT
  
  
json
{
    
        "id": 1,
        "title": "Teste"
    
}


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-title/teste

### Encontrando um sexual orientation através do seu nome.

*OBS*: 

  - Para realizar a busca de um sexual orientation específico é necessário que informe o nome do mesmo.
  - Quando realizar a busca, a primeira letra do nome informado já vai está setada como maiúscula.
  
   - OUTPUT
   
json
{
    
        "id": 1,
        "title": "Teste"
    
}

<hr></hr>
  
# 📌 Repositories

## *POST*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/user/save

### Registrando um usuario.

- INPUT

json
{
    "photoUrl":"https://profilepicture7.com/img/img_dongman/3/1435393346.jpg",
    "name":"Bruno Pinho",
    "birthDate":"21/11/1999",
    "username":"pinhobruno",
    "email":"bruno@email.com",
    "password":"12345",
    "pronoun":"Ele/Dele",
    "gender_id":1,
    "orientation_id":2
}

- OUTPUT (Sem retorno)


<hr></hr>


## *GET*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/user/find-all

### Listando todos os  usuarios.

- OUTPUT

json
[
    {
    "id": 1,
    "photoUrl": "https://profilepicture7.com/img/img_dongman/3/1435393346.jpg",
    "name": "Bruno Pinho",
    "username": "pinhobruno",
    "email": "bruno@email.com",
    "birthDate": "21/11/1999",
    "pronoun": "Ele/Dele",
    "gender": "Masculino",
    "orientation": "Heterossexual"
}
]


<hr></hr>



## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/user/find-by-id/1

### Encontrando um usuario  através do id.

*OBS*: 

  - Para realizar a busca de um usuario específico é necessário que informe o id do mesmo.
  
  - OUTPUT
  
  
json
{
    "id": 1,
    "photoUrl": "https://profilepicture7.com/img/img_dongman/3/1435393346.jpg",
    "name": "Bruno Pinho",
    "username": "pinhobruno",
    "email": "bruno@email.com",
    "birthDate": "21/11/1999",
    "pronoun": "Ele/Dele",
    "gender": "Masculino",
    "orientation": "Heterossexual"
}


<hr></hr>



## *PUT*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/user/update/1

### Atualizando um usuario

*OBS*: 

  - Para ocorrer a atualização de um Usuario é necessário que informe o id do mesmo. 

- INPUT

json
{

    "name":"Bruna Oliveira",
    "username":"brunaoliveira",
    "pronoun":"Ela/Dela",
    "gender_id":2,
    "orientation_id":3
}

- OUTPUT

json
{   
    "name":"Bruna Oliveira",
    "username":"brunaoliveira",
    "pronoun":"Ela/Dela",
    "gender_id":2,
    "orientation_id":3
}


<hr></hr>

## *DELETE*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/user/delete/1

### Deletando um usuario

 *OBS*: 

  - Para ocorrer remoção de  um usuario é necessário que informe o id do mesmo. 
  - Não há retorno.


<hr></hr>

## *GET*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/user/paged-search?page=0&size=30&sort=id,ASC

### Busca paginada dos usuario de forma ascendente pelo id ,começando na  página 0 e listando  30 items por paǵina.

*OBS*: 

  - Parâmetros necessários para ocorrer a paginação: *size,page,sort*
  
  
  - OUTPUT
  
 
json
{
    "content": [
        {
            "id": 1,
            "name": "Bruno Pinho",
            "username": "pinhobruno",
            "email": "bruno@email.com",
            "createdAt": "2021-07-30T18:43:54.551098Z"
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "pageNumber": 0,
        "pageSize": 30,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 1,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "first": true,
    "size": 30,
    "number": 0,
    "numberOfElements": 1,
    "empty": false
}


<hr></hr>

## *GET*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/user/show-user-qnt

*OBS*:  Retorna um Long com a quantidade de usuarios existentes

 - OUTPUT

   1

# 📌 Service

 
## *POST*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/save

### Salvando uma sexual orientation.

- INPUT

json
{
    "title":"Teste"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste"
}


<hr></hr>

## *PUT*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/update/1

### Atualizando uma sexual orientation.

*OBS*: 

  - Para ocorrer a atualização de uma sexual orientation é necessário que informe o id do mesmo. 

- INPUT

json
{
    "title":"Teste123"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste123"
}

<hr></hr>

## *DELETE*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/delete/1

### Deletando uma sexual orientation.

 *OBS*: 

  - Para ocorrer remoção de  uma sexual orientation é necessário que informe o id do mesmo. 
  - Não há retorno.


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-all

### Listando todos os orientations.

- OUTPUT

json
[
    {
        "id": 1,
        "title": "Teste"
    },
    {
        "id": 2,
        "title": "Teste123"
    }
]


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/paged-search?page=0&size=5&sort=title,ASC

### Busca paginada das sexual orientation de forma ascendente ,começando na  página 0 e listando  5 items por paǵina.

*OBS*: 

  - Parâmetros necessários para ocorrer a paginação: *size,page,sort*
  
  
  - OUTPUT
  
 
json
{
"content": [
        {
            "id": 1,
            "title": "Teste"
        },
        {
            "id": 2,
            "title": "Teste123"
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "pageNumber": 0,
        "pageSize": 5,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 2,
    "first": true,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 2,
    "empty": false

}

<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-id/1

### Encontrando uma sexual orientation através do id.

*OBS*: 

  - Para realizar a busca de uma sexual orientation específica é necessário que informe o id do mesmo.
  
  - OUTPUT
  
  
json
{
    
        "id": 1,
        "title": "Teste"
    
}


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-title/teste

### Encontrando um sexual orientation através do seu nome.

*OBS*: 

  - Para realizar a busca de um sexual orientation específico é necessário que informe o nome do mesmo.
  - Quando realizar a busca, a primeira letra do nome informado já vai está setada como maiúscula.
  
   - OUTPUT
   
json
{
    
        "id": 1,
        "title": "Teste"
    
}

<hr></hr>

# 📌 Adapter

 
## *POST*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/save

### Salvando uma sexual orientation.

- INPUT

json
{
    "title":"Teste"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste"
}


<hr></hr>

## *PUT*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/update/1

### Atualizando uma sexual orientation.

*OBS*: 

  - Para ocorrer a atualização de uma sexual orientation é necessário que informe o id do mesmo. 

- INPUT

json
{
    "title":"Teste123"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste123"
}

<hr></hr>

## *DELETE*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/delete/1

### Deletando uma sexual orientation.

 *OBS*: 

  - Para ocorrer remoção de  uma sexual orientation é necessário que informe o id do mesmo. 
  - Não há retorno.


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-all

### Listando todos os orientations.

- OUTPUT

json
[
    {
        "id": 1,
        "title": "Teste"
    },
    {
        "id": 2,
        "title": "Teste123"
    }
]


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/paged-search?page=0&size=5&sort=title,ASC

### Busca paginada das sexual orientation de forma ascendente ,começando na  página 0 e listando  5 items por paǵina.

*OBS*: 

  - Parâmetros necessários para ocorrer a paginação: *size,page,sort*
  
  
  - OUTPUT
  
 
json
{
"content": [
        {
            "id": 1,
            "title": "Teste"
        },
        {
            "id": 2,
            "title": "Teste123"
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "pageNumber": 0,
        "pageSize": 5,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 2,
    "first": true,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 2,
    "empty": false

}

<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-id/1

### Encontrando uma sexual orientation através do id.

*OBS*: 

  - Para realizar a busca de uma sexual orientation específica é necessário que informe o id do mesmo.
  
  - OUTPUT
  
  
json
{
    
        "id": 1,
        "title": "Teste"
    
}


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-title/teste

### Encontrando um sexual orientation através do seu nome.

*OBS*: 

  - Para realizar a busca de um sexual orientation específico é necessário que informe o nome do mesmo.
  - Quando realizar a busca, a primeira letra do nome informado já vai está setada como maiúscula.
  
   - OUTPUT
   
json
{
    
        "id": 1,
        "title": "Teste"
    
}

<hr></hr>

# 📌 Activities

 
## *POST*:  https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/save

### Salvando uma sexual orientation.

- INPUT

json
{
    "title":"Teste"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste"
}


<hr></hr>

## *PUT*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/update/1

### Atualizando uma sexual orientation.

*OBS*: 

  - Para ocorrer a atualização de uma sexual orientation é necessário que informe o id do mesmo. 

- INPUT

json
{
    "title":"Teste123"
}

- OUTPUT

json
{   
    "id":1,
    "title":"Teste123"
}

<hr></hr>

## *DELETE*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/delete/1

### Deletando uma sexual orientation.

 *OBS*: 

  - Para ocorrer remoção de  uma sexual orientation é necessário que informe o id do mesmo. 
  - Não há retorno.


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-all

### Listando todos os orientations.

- OUTPUT

json
[
    {
        "id": 1,
        "title": "Teste"
    },
    {
        "id": 2,
        "title": "Teste123"
    }
]


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/paged-search?page=0&size=5&sort=title,ASC

### Busca paginada das sexual orientation de forma ascendente ,começando na  página 0 e listando  5 items por paǵina.

*OBS*: 

  - Parâmetros necessários para ocorrer a paginação: *size,page,sort*
  
  
  - OUTPUT
  
 
json
{
"content": [
        {
            "id": 1,
            "title": "Teste"
        },
        {
            "id": 2,
            "title": "Teste123"
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "pageNumber": 0,
        "pageSize": 5,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 2,
    "first": true,
    "size": 5,
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 2,
    "empty": false

}

<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-id/1

### Encontrando uma sexual orientation através do id.

*OBS*: 

  - Para realizar a busca de uma sexual orientation específica é necessário que informe o id do mesmo.
  
  - OUTPUT
  
  
json
{
    
        "id": 1,
        "title": "Teste"
    
}


<hr></hr>

## *GET*: https://is-it-safe-api-homolog.herokuapp.com/is-it-safe/orientation/find-by-title/teste

### Encontrando um sexual orientation através do seu nome.

*OBS*: 

  - Para realizar a busca de um sexual orientation específico é necessário que informe o nome do mesmo.
  - Quando realizar a busca, a primeira letra do nome informado já vai está setada como maiúscula.
  
   - OUTPUT
   
json
{
    
        "id": 1,
        "title": "Teste"
    
}

<hr></hr>