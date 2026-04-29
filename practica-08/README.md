# Practica 08: Formularios-Validación

### 01. Formulario vacío con botón deshabilitado
<img src="assets/01-vista_inicial.png" width="400">

**Descripcion:** Se presenta la vista incial, el formulario está limpio al cargar la página. El botón de registrarse se mantiene desactivado.

### 02. Errores de validación
<img src="assets/02-errores.png" width="400">

**Descripcion:** Múltiples campos con borde rojo y mensajes específicos al estar en blanco o con datos incorrectos 

### 03. Campos válidos
<img src="assets/03-campos_validos.png" width="400">

**Descripcion:** La información ingresada cumple con el formato requeirdo, por lo tanto, se presentan campos con borde verde

### 04. Indicador de fuerza de contraseña
<img src="assets/04-contra_nivel1.png" width="300">
<img src="assets/04-contra_nivel2.png" width="300">
<img src="assets/04-contra_nivel3.png" width="300">

**Descripcion:** Indicador de contraseña con tres niveles de fuerza diferente, según que tan segura sea la contraseña (Muy débil, media, fuerte)

### 05. Error de contraseñas no coinciden
<img src="assets/05-error_contra.png" width="400">

**Descripcion:** Las contraseñas no coinciden

### 06. Máscara de teléfono
<img src="assets/06-mascara_tel.png" width="300">

**Descripcion:** Formato (099) 999-9999 que se mantiene mientras el usuario escribe

### 07. Envío exitoso
<img src="assets/07-envio_exitoso.png" width="400">

**Descripcion:** Se muestra un mensaje de éxito confirmando que los datos fueron procesados correctamente
### 08. Consola
<img src="assets/08-consola.png" width="400">

**Descripcion:** Datos impresos al enviar

### Codigo
```javascript
/* =========================
   FUNCIONES DE VALIDACION
========================= */
  validarCampo(campo) {
    const valor = campo.value.trim();
    const nombre = campo.name;
    const tipo = campo.type;
    let error = '';

    // Validar required
    if (campo.hasAttribute('required')) {
      if (tipo === 'checkbox') {
        if (!campo.checked) {
          error = 'Debes aceptar este campo';
        }
      } else if (!valor) {
        error = 'Este campo es obligatorio';
      }
    }

    // Si ya hay error de required, no validar más
    if (error) {
      return { valido: false, error };
    }

    // TODO 4.1.1: Implementar validaciones específicas por nombre de campo
    // Si el campo tiene valor, validar según el nombre del campo
    if (valor) {
      switch (nombre) {
        case 'nombre':
          // TODO 4.1.2: Validar que tenga mínimo 3 caracteres
          if (valor.length < 3) {
            error = 'El nombre debe tener al menos 3 caracteres';
          }
          // TODO 4.1.3: Validar que tenga máximo 50 caracteres
          else if (valor.length > 50) {
            error = 'El nombre no puede superar 50 caracteres';
          }
          // TODO 4.1.4: Validar que solo contenga letras y espacios usando REGEX.soloLetras
          else if (!REGEX.soloLetras.test(valor)) {
            error = 'El nombre solo puede contener letras y espacios';
          }
          break;

        case 'email':
          // TODO 4.1.5: Validar formato de email usando REGEX.email
          if (!REGEX.email.test(valor)) {
            error = 'Formato de email inválido';
          }
          break;

        case 'telefono':
          // TODO 4.1.6: Validar que tenga 10 dígitos usando REGEX.telefono
          //   Primero quitar caracteres no numéricos con .replace(/\D/g, '')
          if (!REGEX.telefono.test(valor.replace(/\D/g, ''))) {
            error = 'El teléfono debe tener exactamente 10 dígitos';
          }
          break;

        case 'fecha_nacimiento':
          // TODO 4.2.1: Validar que el usuario sea mayor de 18 años
          //   Crear objeto Date, calcular edad, validar rango
          const fechaNac = new Date(valor);
          const hoy = new Date();
          const edad = hoy.getFullYear() - fechaNac.getFullYear();
          const mesActual = hoy.getMonth() - fechaNac.getMonth();
          
          let edadReal = edad;
          if (mesActual < 0 || (mesActual === 0 && hoy.getDate() < fechaNac.getDate())) {
            edadReal--;
          }

          if (edadReal < 18) {
            error = 'Debes ser mayor de 18 años';
          } else if (edadReal > 120) {
            error = 'Fecha de nacimiento inválida';
          }
          break;

        case 'genero':
          // TODO 4.2.2: Validar que se haya seleccionado un género
          if (!valor || valor === '') {
            error = 'Debes seleccionar un género';
          }
          break;

        case 'password':
          // TODO 4.2.3: Validar requisitos de contraseña
          if (valor.length < 8) {
            error = 'La contraseña debe tener al menos 8 caracteres';
          } else if (!/[A-Z]/.test(valor)) {
            error = 'Debe tener al menos una letra mayúscula';
          } else if (!/[a-z]/.test(valor)) {
            error = 'Debe tener al menos una letra minúscula';
          } else if (!/[0-9]/.test(valor)) {
            error = 'Debe tener al menos un número';
          }
          break;

        case 'confirmar_password':
          // TODO 4.2.4: Validar que coincida con la contraseña principal
          const passwordInput = document.querySelector('[name="password"]');
          if (passwordInput && valor !== passwordInput.value) {
            error = 'Las contraseñas no coinciden';
          }
          break;
      }
    }

    return {
      valido: error === '',
      error
    };
  },
    /**
   * Validar todos los campos del formulario
   * @param {HTMLFormElement} form - El formulario a validar
   * @returns {boolean} - true si todos los campos son válidos
   */
  validarFormulario(form) {
    // TODO 4.3.1: Seleccionar todos los campos del formulario
    const campos = form.querySelectorAll('input, select, textarea');
    
    // TODO 4.3.2: Inicializar variable todosValidos en true
    let todosValidos = true;

    // TODO 4.3.3: Iterar cada campo, validarlo, y actualizar todosValidos
    campos.forEach(campo => {
      const resultado = this.validarCampo(campo);
      
      if (!resultado.valido) {
        mostrarError(campo, resultado.error);
        todosValidos = false;
      } else {
        limpiarError(campo);
      }
    });

    // TODO 4.3.4: Retornar todosValidos
    return todosValidos;
  },
```

```javascript
/* =========================
   COMPONENTES
========================= */

function MensajeError(mensaje) {
  // TODO 5.2.1: Crear un div con className 'mensaje-error'
  const container = document.createElement('div');
  container.className = 'mensaje-error';

  // TODO 5.2.2: Crear un <strong> con textContent '✗ Error'
  const titulo = document.createElement('strong');
  titulo.textContent = '✗ Error';

  // TODO 5.2.3: Crear un <p> con textContent igual al parámetro mensaje
  const texto = document.createElement('p');
  texto.textContent = mensaje;

  // TODO 5.2.4: Agregar titulo y texto al container con appendChild
  container.appendChild(titulo);
  container.appendChild(texto);

  // TODO 5.2.5: Retornar el container
  return container;
}

/**
 * Componente para mostrar los datos del registro
 * @param {object} datos - Objeto con los datos del formulario
 * @returns {HTMLElement} - Elemento div del DOM
 */
function ResultadoCard(datos) {
  const card = document.createElement('div');
  card.className = 'resultado-card';

  const titulo = document.createElement('h3');
  titulo.textContent = 'Datos registrados correctamente';
  card.appendChild(titulo);

  // Mapeo de nombres de campos a etiquetas legibles
  const labels = {
    nombre: 'Nombre completo',
    email: 'Email',
    telefono: 'Teléfono',
    fecha_nacimiento: 'Fecha de nacimiento',
    genero: 'Género',
    password: 'Contraseña',
    terminos: 'Términos aceptados'
  };

  // TODO 5.3.1: Iterar cada entrada del objeto datos con Object.entries()
  Object.entries(datos).forEach(([clave, valor]) => {
    // Crear item
    const item = document.createElement('div');
    item.className = 'resultado-item';

    const label = document.createElement('strong');
    label.textContent = labels[clave] || clave;

    const valorSpan = document.createElement('span');
    
    // Formatear valores especiales
    if (clave === 'password') {
      valorSpan.textContent = '•'.repeat(valor.length);
    } else if (clave === 'terminos') {
      valorSpan.textContent = valor ? 'Sí' : 'No';
    } else if (clave === 'genero') {
      const generos = {
        masculino: 'Masculino',
        femenino: 'Femenino',
        otro: 'Otro',
        prefiero_no_decir: 'Prefiero no decir'
      };
      valorSpan.textContent = generos[valor] || valor;
    } else if (clave === 'fecha_nacimiento') {
      const fecha = new Date(valor + 'T00:00:00');
      valorSpan.textContent = fecha.toLocaleDateString('es-ES', {
        day: '2-digit',
        month: 'long',
        year: 'numeric'
      });
    } else {
      valorSpan.textContent = valor;
    }

    item.appendChild(label);
    item.appendChild(valorSpan);
    card.appendChild(item);
  });

  return card;
}
```
