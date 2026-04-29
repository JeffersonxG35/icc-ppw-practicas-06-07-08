# PRACTICA 06: Fetch Api

### 1. Datos cargados desde la API
<img src="assets/01-lista.png" width="400">

**Descripcion:** Se obtienen 20 registros desde la API con GET.

### 2. Post creado
<img src="assets/02-post-creado.png" width="400">
<img src="assets/02-post-creadoo.png" width="400">

**Descripcion:** Se crea un registro nuevo y se actualiza el contador de posts en la interfaz.

### 3. Post eliminado
<img src="assets/03-post-eliminado.png" width="400">
<img src="assets/03-post-eliminadoo.png" width="400">

**Descripcion:** Se elimina un registro existente y se actualiza el contador de posts.

### 4. DevTools Network
![DevTools Network](assets/04-peticiones.png)

**Descripcion:** Visualización de la pestaña Network que muestra las peticiones HTTP.

### 5. Código
```javascript
'use strict';

/* =========================
   API SERVICE
========================= */

const ApiService = {
  baseUrl: 'https://jsonplaceholder.typicode.com',

  async request(endpoint, options = {}) {
    const url = `${this.baseUrl}${endpoint}`;
    const config = {
      headers: {
        'Content-Type': 'application/json',
        ...options.headers
      },
      ...options
    };

    try {
      const response = await fetch(url, config);
      if (!response.ok) {
        throw new Error(`HTTP Error: ${response.status} ${response.statusText}`);
      }
      if (response.status === 204) {
        return null;
      }

      return await response.json();

    } catch (error) {
      console.error('Error en petición:', error);
      throw error;
    }
  },
   
  async getPosts(limit = 10) {
       return this.request(`/posts?_limit=${limit}`);
  },

  async getPostById(id) {
       return this.request(`/posts/${id}`);
  },
 
  async createPost(postData) {
  
       return this.request('/posts', {
         method: 'POST',
         body: JSON.stringify(postData)
       });
  },
  
  async updatePost(id, postData) {
       return this.request(`/posts/${id}`, {
         method: 'PUT',
         body: JSON.stringify(postData)
       });
  },

  async deletePost(id) {
       return this.request(`/posts/${id}`, {
         method: 'DELETE'
       });
  },

  async getPostsByUser(userId) {
    return this.request(`/posts?userId=${userId}`);
  }
};


```


```javascript
'use strict';

/* =========================
   COMPONENTES
========================= */
function PostCard(post) {

  const article = document.createElement('article');
  article.className = 'post-card fade-in';
  article.dataset.id = post.id;

  const header = document.createElement('div');
  header.className = 'post-card-header';

  const title = document.createElement('h3');
  title.className = 'post-card-title';
  title.textContent = post.title;

  const badge = document.createElement('span');
  badge.className = 'post-card-id';
  badge.textContent = `#${post.id}`;

  header.appendChild(title);
  header.appendChild(badge);

  const body = document.createElement('p');
  body.className = 'post-card-body';
  body.textContent = post.body;

  const footer = document.createElement('div');
  footer.className = 'post-card-footer';

  const btnEditar = document.createElement('button');
  btnEditar.className = 'btn-editar';
  btnEditar.textContent = 'Editar';
  btnEditar.dataset.action = 'editar';
  btnEditar.dataset.id = post.id;

  const btnEliminar = document.createElement('button');
  btnEliminar.className = 'btn-eliminar';
  btnEliminar.textContent = 'Eliminar';
  btnEliminar.dataset.action = 'eliminar';
  btnEliminar.dataset.id = post.id;

  footer.appendChild(btnEditar);
  footer.appendChild(btnEliminar);

  article.appendChild(header);
  article.appendChild(body);
  article.appendChild(footer);

  return article;
}

function Spinner() {
  const container = document.createElement('div');
  container.className = 'loading';

  const spinner = document.createElement('div');
  spinner.className = 'spinner';

  const texto = document.createElement('p');
  texto.textContent = 'Cargando posts...';

  container.appendChild(spinner);
  container.appendChild(texto);

  return container;
}

function MensajeError(mensaje) {
  const container = document.createElement('div');
  container.className = 'error';

  const titulo = document.createElement('strong');
  titulo.textContent = 'Error';

  const texto = document.createElement('p');
  texto.textContent = mensaje;

  container.appendChild(titulo);
  container.appendChild(texto);

  return container;
}

function MensajeExito(mensaje) {
  const container = document.createElement('div');
  container.className = 'success';

  const texto = document.createElement('p');
  texto.textContent = mensaje;

  container.appendChild(texto);
  return container;
}


function EstadoVacio() {
  const container = document.createElement('div');
  container.className = 'estado-vacio';

  const texto = document.createElement('p');
  texto.textContent = 'No hay posts para mostrar';

  container.appendChild(texto);

  return container;
}

function renderizarPosts(posts, contenedor) {
  contenedor.innerHTML = '';

  if (posts.length === 0) {
    contenedor.appendChild(EstadoVacio());
    return;
  }

  posts.forEach(post => {
    const postElement = PostCard(post);
    contenedor.appendChild(postElement);
  });
}

function mostrarCargando(contenedor) {
  contenedor.innerHTML = '';
  contenedor.appendChild(Spinner());
}


function mostrarMensajeTemporal(contenedor, elemento, duracion = 3000) {
  contenedor.innerHTML = '';
  contenedor.appendChild(elemento);
  contenedor.classList.remove('oculto');

  if (duracion > 0) {
    setTimeout(() => {
      contenedor.classList.add('oculto');
    }, duracion);
  }
}

```