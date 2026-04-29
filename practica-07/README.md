# Practica 07: Storage

### 1. Lista con datos persistentes
<img src="assets/01-lista.png" width="400" >
<img src="assets/02-persistencia.png" width="400" >

> **Descripción:** Se crearon 3 tareas y al recargar el navegador, estos persisten

### 2. Elección de tema
<img src="assets/03-tema.png" width="400" >

> **Descripción:** El tema seleccionado se guarda en el navegador, permitiendo que se mantenga la selección, aún después de recargar la página

### 3. DevTools - Local Storage
<img src="assets/04-local_storage.png" width="500"> 

> **Descripción:** En DevTools > Application > Local Storage se ven los datos de tareas_lista y tema_app con el JSON

## Código
```javascript
'use strict';

/* =========================
   SELECCIÓN DE ELEMENTOS DOM
========================= */

const formTarea = document.getElementById('form-tarea');
const inputTarea = document.getElementById('input-tarea');
const listaTareas = document.getElementById('lista-tareas');
const mensajeEstado = document.getElementById('mensaje-estado');
const btnLimpiar = document.getElementById('btn-limpiar');
const themeBtns = document.querySelectorAll('[data-theme]');

/* =========================
   ESTADO GLOBAL
========================= */

let tareas = []; // Array de tareas en memoria

// ❌ MAL - innerHTML puede causar problemas de seguridad
function crearTareaInnerHTML(tarea) {
    return `<li>${tarea.texto}</li>`; // Si texto contiene <script>, se ejecuta!
}

// ✅ BIEN - createElement es seguro
function crearTarea(tarea) {
    const li = document.createElement('li');
    li.textContent = tarea.texto; // textContent escapa HTML automáticamente
    return li;
}

/**
 * TODO 5.2.1: Crear elemento de tarea con createElement
 * @param {Object} tarea - { id, texto, completada }
 * @returns {HTMLElement} Elemento <li>
 */
function crearElementoTarea(tarea) {
    const li = document.createElement('li');
    li.className = 'task-item';
    li.dataset.id = tarea.id;

    if (tarea.completada) {
        li.classList.add('task-item--completed');
    }

    const checkbox = document.createElement('input');
    checkbox.type = 'checkbox';
    checkbox.className = 'task-item__checkbox';
    checkbox.checked = tarea.completada;

    const span = document.createElement('span');
    span.className = 'task-item__text';
    span.textContent = tarea.texto;  // Usar textContent, NO innerHTML

    const btnEliminar = document.createElement('button');
    btnEliminar.className = 'btn btn--danger btn--small';
    btnEliminar.textContent = '🗑️';

    const divAcciones = document.createElement('div');
    divAcciones.className = 'task-item__actions';
    divAcciones.appendChild(btnEliminar);

    li.appendChild(checkbox);
    li.appendChild(span);
    li.appendChild(divAcciones);

    checkbox.addEventListener('change', () => toggleTarea(tarea.id));
    btnEliminar.addEventListener('click', () => eliminarTarea(tarea.id));
    return li;
}

function renderizarTareas() {
    listaTareas.innerHTML = '';

    if (tareas.length === 0) {
        const divVacio = document.createElement('div');
        divVacio.className = 'empty-state';
        const p = document.createElement('p');
        p.textContent = '🎉 No hay tareas. ¡Agrega una para comenzar!';
        divVacio.appendChild(p);
        listaTareas.appendChild(divVacio);
        return;
    }

    tareas.forEach(tarea => {
        const elemento = crearElementoTarea(tarea);
        listaTareas.appendChild(elemento);
    });
}

/**
 * Mostrar mensaje temporal
 * @param {string} texto - Texto del mensaje
 * @param {string} tipo - 'success' o 'error'
 */
function mostrarMensaje(texto, tipo = 'success') {
    mensajeEstado.textContent = texto;
    mensajeEstado.className = `mensaje mensaje--${tipo}`;
    mensajeEstado.classList.remove('oculto');

    setTimeout(() => {
        mensajeEstado.classList.add('oculto');
    }, 3000);
}

function cargarTareas() {
    tareas = TareaStorage.getAll();
    renderizarTareas();
}

/**
 * TODO 6.2.1: Agregar nueva tarea
 * @param {string} texto - Texto de la tarea
 */
function agregarTarea(texto) {
    if (!texto.trim()) {
        mostrarMensaje('El texto no puede estar vacío', 'error');
        return;
    }

    const nueva = TareaStorage.crear(texto);
    tareas = TareaStorage.getAll();
    renderizarTareas();
    mostrarMensaje(`✓ Tarea "${nueva.texto}" agregada`);
}

function toggleTarea(id) {
    TareaStorage.toggleCompletada(id);
    tareas = TareaStorage.getAll();
    renderizarTareas();
}

function eliminarTarea(id) {
    const tarea = tareas.find(t => t.id === id);
    if (!tarea) return;
    if (!confirm(`¿Eliminar "${tarea.texto}"?`)) return;

    TareaStorage.eliminar(id);

    tareas = TareaStorage.getAll();
    renderizarTareas();

    mostrarMensaje('Tarea eliminada correctamente', 'error');
}

function limpiarTodo() {
    if (tareas.length === 0) {
        mostrarMensaje('No hay tareas para eliminar', 'error');
        return;
    }

    if (!confirm('¿Desea eliminar todas las tareas?')) return;
    TareaStorage.limpiarTodo();
    tareas = [];
    renderizarTareas();
    mostrarMensaje('Todas las tareas han sido eliminadas');
}

/**
 * TODO 7.1.1: Aplicar tema
 * @param {string} nombreTema - 'claro' o 'oscuro'
 */
function aplicarTema(nombreTema) {
    if (nombreTema === 'oscuro') {
        document.documentElement.style.setProperty('--bg-primary', '#1a1a2e');
        document.documentElement.style.setProperty('--bg-secondary', '#16213e');
        document.documentElement.style.setProperty('--card-bg', '#16213e');
        document.documentElement.style.setProperty('--text-primary', '#ffffff');
        document.documentElement.style.setProperty('--border-color', '#2d4059');
        document.documentElement.style.setProperty('--shadow', 'rgba(0, 0, 0, 0.3)');
    } else {
        document.documentElement.style.removeProperty('--bg-primary');
        document.documentElement.style.removeProperty('--bg-secondary');
        document.documentElement.style.removeProperty('--card-bg');
        document.documentElement.style.removeProperty('--text-primary');
        document.documentElement.style.removeProperty('--text-secondary');
        document.documentElement.style.removeProperty('--border-color');
        document.documentElement.style.removeProperty('--shadow');
    }

    themeBtns.forEach(btn => {
        btn.classList.toggle('theme-btn--active', btn.dataset.theme === nombreTema);
    });

    TemaStorage.setTema(nombreTema);
}
/* =========================
   EVENTOS
========================= */

formTarea.addEventListener('submit', (e) => {
    e.preventDefault();
    const texto = inputTarea.value.trim();
    agregarTarea(texto);
    inputTarea.value = '';
});
btnLimpiar.addEventListener('click', limpiarTodo);

themeBtns.forEach(btn => {
    btn.addEventListener('click', () => {
        aplicarTema(btn.dataset.theme);
    });
});

/* =========================
   INICIALIZACIÓN
========================= */

const temaGuardado = TemaStorage.getTema();
aplicarTema(temaGuardado);

cargarTareas();

if (tareas.length === 0) {
    mostrarMensaje('👋 Bienvenido! Agrega tu primera tarea', 'success');
}
```

```javascript
'use strict';

/* =========================
   SERVICIO DE STORAGE
========================= */

const TareaStorage = {
    CLAVE: 'tareas_lista',

    /**
     * Obtener todas las tareas desde localStorage
     * @returns {Array} Array de tareas
     */
    getAll() {
        try {
            const datos = localStorage.getItem(this.CLAVE);
            if (!datos) {
                return [];
            }
            return JSON.parse(datos);
        } catch (error) {
            console.error('Error al leer tareas:', error);
            return [];
        }
    },

    /**
     * Guardar todas las tareas en localStorage
     * @param {Array} tareas - Array de tareas
     */
    guardar(tareas) {
        try {
            localStorage.setItem(this.CLAVE, JSON.stringify(tareas));
        } catch (error) {
            console.error('Error al guardar tareas:', error);
        }
    },

    // Los siguientes métodos se completan abajo...

    /**
     * TODO 4.2.1: Crear una nueva tarea
     * @param {string} texto - Texto de la tarea
     * @returns {Object} Tarea creada
     */
    crear(texto) {
        // TODO 4.2.1.1: Obtener todas las tareas con this.getAll()
        const tareas = this.getAll();
        // TODO 4.2.1.2: Crear objeto nueva tarea con:
        //   - id: Date.now() (ID único usando timestamp)
        //   - texto: texto.trim() (sin espacios al inicio/fin)
        //   - completada: false
        const nueva = {
            id: Date.now(),
            texto: texto.trim(),
            completada: false
        };
        // TODO 4.2.1.3: Agregar la nueva tarea al array con push()
        tareas.push(nueva);

        // TODO 4.2.1.4: Guardar el array actualizado con this.guardar(tareas)
        this.guardar(tareas);
        // TODO 4.2.1.5: Retornar el objeto nueva

        return nueva;
    },

    /**
     * TODO 4.2.2: Alternar estado completada/pendiente
     * @param {number} id - ID de la tarea
     */
    toggleCompletada(id) {
        // TODO 4.2.2.1: Obtener todas las tareas
        const tareas = this.getAll();
        // TODO 4.2.2.2: Buscar la tarea con find() usando t => t.id === id
        const tarea = tareas.find(t => t.id === id);
        // TODO 4.2.2.3: Si existe, invertir su propiedad completada (!tarea.completada)
        if (tarea) {
            tarea.completada = !tarea.completada;
            // TODO 4.2.2.4: Guardar el array actualizado
            this.guardar(tareas);
        }
    },

    /**
     * TODO 4.2.3: Eliminar una tarea
     * @param {number} id - ID de la tarea
     */
    eliminar(id) {
        // TODO 4.2.3.1: Obtener todas las tareas
        const tareas = this.getAll();

        // TODO 4.2.3.2: Filtrar el array para excluir la tarea con ese id
        //   const filtradas = tareas.filter(t => t.id !== id);
        const filtradas = tareas.filter(t => t.id !== id);

        // TODO 4.2.3.3: Guardar el array filtrado
        this.guardar(filtradas);
    },

    /**
     * TODO 4.2.4: Eliminar todas las tareas
     */
    limpiarTodo() {
        // TODO 4.2.4.1: Usar localStorage.removeItem(this.CLAVE) para eliminar la clave completa
        localStorage.removeItem(this.CLAVE);
    }
};
/* =========================
   SERVICIO DE TEMA
========================= */

const TemaStorage = {
  CLAVE: 'tema_app',

  getTema() {
    return localStorage.getItem(this.CLAVE) || 'claro';
  },

  setTema(tema) {
    localStorage.setItem(this.CLAVE, tema);
  }
};


```