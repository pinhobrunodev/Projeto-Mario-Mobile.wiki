# Telas Figma do Projeto:
![MainActivity](https://github.com/pinhobrunodev/Projeto-Mario-Mobile/blob/master/wiki_images/MainActivity.jpg)
![MainActivity2](https://github.com/pinhobrunodev/Projeto-Mario-Mobile/blob/master/wiki_images/MainActivity2.png)

## Figma do projeto: (https://www.figma.com/file/W1ODZNA05S7nNyJjDglrwm/SeuGIT?node-id=0%3A1)


# 📌 Model

## *USUARIO*: Entidade que receberá os seguintes atributos com seus respectivos Geters e Setters, Construtor e Mapeamento Objeto-Relacional para futura persistência no banco de dados Room:

- Long usuarioId
- String login
- String name
- String followers
- String following

## Source Code:
```
package br.com.ucsal.pinhobrunodev.tarefamobile.model;


import androidx.room.Entity;
import androidx.room.PrimaryKey;

import java.io.Serializable;

@Entity
public class Usuario implements Serializable {

    @PrimaryKey
    private Long usuarioId;
    private String login;
    private String name;
    private String followers;
    private String following;

    public Usuario(){

    }

    public Long getUsuarioId() {
        return usuarioId;
    }

    public void setUsuarioId(Long usuarioId) {
        this.usuarioId = usuarioId;
    }

    public String getLogin() {
        return login;
    }

    public void setLogin(String login) {
        this.login = login;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getFollowers() {
        return followers;
    }

    public void setFollowers(String followers) {
        this.followers = followers;
    }

    public String getFollowing() {
        return following;
    }

    public void setFollowing(String following) {
        this.following = following;
    }
}

```

### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/model/Usuario.java


# 📌 BD

## *Db*: Classe que retorna uma instância do banco de dados Room.

## Source Code:
```
package br.com.ucsal.pinhobrunodev.tarefamobile.bd;

import android.content.Context;

import androidx.room.Database;
import androidx.room.Room;
import androidx.room.RoomDatabase;

import br.com.ucsal.pinhobrunodev.tarefamobile.model.Usuario;
import br.com.ucsal.pinhobrunodev.tarefamobile.repositories.UsuarioRepository;

@Database(entities = {Usuario.class}, exportSchema = false, version = 1)
public abstract class Db extends RoomDatabase {

    private static final String DB_NAME = "GITHUB_REGISTRATION";
    private static Db instance;

    public static synchronized Db getInstance(Context context) {
        if (instance == null) {
            instance = Room
                    .databaseBuilder(context, Db.class, DB_NAME)
                    .allowMainThreadQueries()
                    .build();
        }
        return instance;
    }

    public abstract UsuarioRepository usuarioRepository();

}

```

### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/bd/Db.java


  
# 📌 Repositories

## *UsuarioRepository*: Data Access Object que realizará o acesso ao banco de dados para realizar as Transações. Nele estão contidos dois Métodos:
- Uma Query findAll que retorna uma Lista com todos as entidades Usuário contidas na Tabela "usuario" do Room.
- Um Insert que insere uma Entidade Usuario na tabela "usuario" do Room.

## Source Code:
```
package br.com.ucsal.pinhobrunodev.tarefamobile.repositories;

import androidx.room.Dao;
import androidx.room.Insert;
import androidx.room.Query;

import java.util.List;

import br.com.ucsal.pinhobrunodev.tarefamobile.model.Usuario;

@Dao
public interface UsuarioRepository {


    @Query("SELECT * FROM usuario")
    List<Usuario> findAll();


    @Insert
    void insert(Usuario usuario);
}

```

### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/repositories/UsuarioRepository.java


# 📌 Service

## *GitHubWebService*: Classe que Extende uma AsynkTask e realiza uma HttpUrlConnection com a Api Externa do Github, setando os seguintes Parâmetros de Requisição:

- Método HTTP GET
- Content-Type JSON
- Accept JSON
- DoOutput TRUE
- ConnectionTimeout 4000 Milisegundos

## Caso haja uma IOException, ele retorna a StackTrace estourada da Excessão

### A classe então retorna como resposta o Usuário retornado pela API do github, após passar o nome recebido (String username) em seu Construtor como Parâmetro de Requisição na URL ("https://api.github.com/users/username") Montada no corpo do Método Sobrescrito

## Source Code:
```
package br.com.ucsal.pinhobrunodev.tarefamobile.service;

import android.os.AsyncTask;
import android.widget.Toast;

import com.google.gson.Gson;

import java.io.IOException;
import java.net.HttpURLConnection;
import java.net.URL;
import java.util.Scanner;

import br.com.ucsal.pinhobrunodev.tarefamobile.model.Usuario;

public class GitHubWebService extends AsyncTask<Void, Void, Usuario> {

    private String username;

    public GitHubWebService(String username) {
        this.username = username;
    }

    private String baseUrl = "https://api.github.com/users/";

    @Override
    protected Usuario doInBackground(Void... voids) {

        StringBuilder resposta = new StringBuilder();


            try {
                URL url = new URL(baseUrl + this.username.trim());
                HttpURLConnection connection = (HttpURLConnection) url.openConnection();
                connection.setRequestMethod("GET");
                connection.setRequestProperty("Content-type", "application/json");
                connection.setRequestProperty("Accept", "application/json");
                connection.setDoOutput(true);
                connection.setConnectTimeout(4000);
                connection.connect();

                Scanner scanner = new Scanner(url.openStream());
                while (scanner.hasNext()) {
                    resposta.append(scanner.next());
                }
            } catch (IOException e) {
                e.printStackTrace();
            }

        return new Gson().fromJson(resposta.toString(), Usuario.class);
    }
}

```

### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/service/GitHubWebService.java

 
# 📌 Adapter

## *UsuarioAdapter*: Classe que Extende um BaseAdapter e recebe os seguintes Atributos: u
- List<Usuario> usuarios-Accept JSON
- Context context
- Db db

## A classe então utiliza o Contexto e a Lista de Usuários criados em seu Construtor e Instancia as seguintes TextViews no Método getView(int position, View view, ViewGroup viewGroup):
- nome
- nickname
- followers
- following

## Logo após, o Método instancia um Objeto usuário através da lista usuarios e, por meio dos Getters desse objeto, seta cada uma dessas Views com seus respectivos Atributos Correspondentes, retornando assim a View preenchida.

## Source Code:
```
package br.com.ucsal.pinhobrunodev.tarefamobile.adapter;

import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.BaseAdapter;
import android.widget.TextView;

import java.util.List;

import br.com.ucsal.pinhobrunodev.tarefamobile.R;
import br.com.ucsal.pinhobrunodev.tarefamobile.bd.Db;
import br.com.ucsal.pinhobrunodev.tarefamobile.model.Usuario;

public class UsuarioAdapter extends BaseAdapter {


    private List<Usuario> usuarios;
    private Context context;
    private Db db;

    public UsuarioAdapter(Context context, List<Usuario> usuarios) {
        this.context = context;
        this.usuarios = usuarios;
    }

    @Override
    public int getCount() {
        return usuarios.size();
    }

    @Override
    public Usuario getItem(int position) {
        return usuarios.get(position);
    }

    @Override
    public long getItemId(int position) {
        return position;
    }

    @Override
    public View getView(int position, View view, ViewGroup viewGroup) {
        if (view == null) {
            view = LayoutInflater.from(context).inflate(R.layout.item_lista, viewGroup, false);
        }

        TextView nome = view.findViewById(R.id.nome);
        TextView nickname = view.findViewById(R.id.nickname);
        TextView followers = view.findViewById(R.id.followers);
        TextView following = view.findViewById(R.id.following);


        Usuario usuario = usuarios.get(position);

        nome.setText("Nome: "+usuario.getName());
        nickname.setText("Nickname: "+usuario.getLogin());
        followers.setText("Followers: "+usuario.getFollowers());
        following.setText("Following: "+usuario.getFollowing());


        return view;
    }



}

```

### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/adapter/UsuarioAdapter.java


# 📌 Activities

## *MainActivity*: Classe de MainActivity que representa a Tela Inicial, recebendo assim o nome do Usuário a ser buscado por meio da inserção por parte do usuário em um input. Possui também um button, onde o evento .setOnClickListener() Chama uma função que transformará a View username em string e passará como parâmetro para a execução do Método execute() da Classe GithubWebService para o retorno de um Objeto Usuário, para logo após realizar a Persistência desse Objeto no Banco de Dados Room (Db db) e então seta uma Intent para encaminhar à Segunda Página (MainActivity2) e então inicia essa Intent através da chamada startActivity(). Caso haja uma InterruptedException ou uma ExecutionException, ele retorna a StackTrace estourada da Excessão.

### Obs :
<code>Caso o usuário informe um "username" que não exista na base de dados do GitHub irá disparar uma mensagem informando que o usuário não existe, além disso, 
se não for informado nenhum valor e o usuário tentar submeter dessa forma , uma mensagem de erro escrito "O Texto está vazio" irá aparecer.</code>

## Source Code:
```package br.com.ucsal.pinhobrunodev.tarefamobile.activities;

import androidx.appcompat.app.AppCompatActivity;

import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import java.util.concurrent.ExecutionException;

import br.com.ucsal.pinhobrunodev.tarefamobile.R;
import br.com.ucsal.pinhobrunodev.tarefamobile.bd.Db;
import br.com.ucsal.pinhobrunodev.tarefamobile.model.Usuario;
import br.com.ucsal.pinhobrunodev.tarefamobile.repositories.UsuarioRepository;
import br.com.ucsal.pinhobrunodev.tarefamobile.service.GitHubWebService;

public class MainActivity extends AppCompatActivity {

    private EditText username;
    private Button button;
    private Db db;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        db = Db.getInstance(this);
        username = findViewById(R.id.username);
        button   =  findViewById(R.id.button);

        button.setOnClickListener(view -> {
            String usernameInput = username.getText().toString();
            if(usernameInput.isEmpty()){
                Toast.makeText(MainActivity.this, "O Texto está vazio", Toast.LENGTH_SHORT).show();
                return;
            }
            try {
               Usuario usuario = new GitHubWebService(usernameInput).execute().get();
                if(usuario == null){
                    Toast.makeText(MainActivity.this, "Username : "+usernameInput+", não existe.", Toast.LENGTH_SHORT).show();
                    return;
                }
                db.usuarioRepository().insert(usuario);
                Intent intent = new Intent(MainActivity.this, MainActivity2.class);
                startActivity(intent);
            } catch (InterruptedException | ExecutionException e) {
                e.printStackTrace();
            }
        });

    }
}
```


### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/activities/MainActivity.java

## *MainActivity2*: Classe de MainActivity que representa a Tela Secundária, onde haverá o Display do findAllUsers do Room. Ao ser carregada, ela chama o método void configureAdapter(), que instanciará um novo Objeto UsuarioAdapter utilizando a MainActivity2 e um findAll do usuarioRepository (acessado pelo Objeto db) como Parâmetros. Por fim, ele seta o Adapter da listView passan esse Objeto usuarioAdapter como parâmetro. Dessa forma, a MainActivity2 dá display de todos os Usuários existentes no Banco de Dados Room.

## Source Code:
```
package br.com.ucsal.pinhobrunodev.tarefamobile.activities;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;
import android.widget.ListView;

import br.com.ucsal.pinhobrunodev.tarefamobile.R;
import br.com.ucsal.pinhobrunodev.tarefamobile.adapter.UsuarioAdapter;
import br.com.ucsal.pinhobrunodev.tarefamobile.bd.Db;
import br.com.ucsal.pinhobrunodev.tarefamobile.repositories.UsuarioRepository;

public class MainActivity2 extends AppCompatActivity {

    private ListView listView;
    private UsuarioAdapter usuarioAdapter;
    private Db db;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main2);
        db = Db.getInstance(this);
        listView = findViewById(R.id.listview);
        configureAdapter();
    }

    private void configureAdapter() {
        usuarioAdapter = new UsuarioAdapter(this, db.usuarioRepository().findAll());
        listView.setAdapter(usuarioAdapter);
    }

}
```
### *PATH*:  Projeto-Mario-Mobile/app/src/main/java/br/com/ucsal/pinhobrunodev/tarefamobile/activities/MainActivity2.java

