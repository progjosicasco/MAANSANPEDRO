# Configuración del Formulario de Contacto

## Información General del Formulario Creado

El formulario ha sido actualizado con los siguientes cambios:

### ✅ Campos Agregados:
- **Teléfono**: Pre-llenado con `3329532281`
- **Empresa**: Pre-llenada con `Nort IT`
- **Nombre**: Pre-llenado con `Josias`
- **Email**: Campo requerido (del visitante)
- **Tipo de problema**: Selector con 7 opciones
- **Mensaje**: Campo de texto para la consulta

### 📧 Configuración de Email a: `josycasco@gmail.com`

## Instrucciones para Activar el Envío de Emails

El formulario está configurado para usar **Web3Forms**, un servicio GRATUITO que no requiere backend.

### Paso 1: Registrarse en Web3Forms

1. Ve a https://www.web3forms.com/
2. Click en "Sign Up" (arriba a la derecha)
3. Completa el registro con tu email (josycasco@gmail.com)
4. Verifica tu email

### Paso 2: Obtener tu Access Key

1. Después de verificar, entra a tu dashboard
2. Busca la sección "API Keys" o "Integration"
3. Copia tu **Access Key** (es una cadena de caracteres larga)

### Paso 3: Actualizar el Formulario

1. Abre el archivo `index.html`
2. Busca esta línea en el formulario:
   ```html
   <input type="hidden" name="access_key" value="5e5302d1-d5b3-4e2f-ad4e-8c9f3e2d4c1a" />
   ```

3. Reemplaza el valor (el ID) con tu Access Key de Web3Forms:
   ```html
   <input type="hidden" name="access_key" value="TU_ACCESS_KEY_AQUI" />
   ```

4. Guarda los cambios

### ¿Listo! 

Ahora el formulario enviará todos los mensajes a `josycasco@gmail.com` con:
- Nombre: Josias
- Empresa: Nort IT  
- Teléfono: 3329532281
- Email del visitante
- Tipo de problema
- Mensaje detallado

## Información del Formulario

**Campos del Email que recibirás:**
```
Nombre: Josias
Email: [email del visitante]
Teléfono: 3329532281
Empresa: Nort IT
Tipo de Problema: [lo que seleccionó]
Mensaje: [consulta del visitante]
```

## Alternativa: Si prefieres usar Formspree

Si prefieres **Formspree** en lugar de Web3Forms:

1. Ve a https://formspree.io/
2. Click en "Sign Up"
3. Registra el formulario con tu email
4. Obtén tu ID de formulario (ej: `f/abc123def456`)
5. Busca en el HTML esta línea:
   ```html
   <form id="contactForm" method="POST" action="https://api.web3forms.com/submit" novalidate>
   ```
6. Cámbiala por:
   ```html
   <form id="contactForm" method="POST" action="https://formspree.io/f/TU_ID_AQUI" novalidate>
   ```

## Notas Importantes

- ✅ El formulario tiene validación en el cliente
- ✅ Los datos se envían de forma segura (HTTPS)
- ✅ Los valores por defecto (Josias, Nort IT, 3329532281) se mantienen en cada envío
- ✅ Los visitantes pueden modificar su nombre y email antes de enviar
- ✅ Recibirás una notificación en josycasco@gmail.com por cada consulta

## Soporte

Si tienes problemas:
1. Verifica que el Access Key sea correcto
2. Revisa la consola del navegador (F12) para ver errores
3. Asegúrate de haber verificado tu email en Web3Forms

¡Listo! Tu formulario de contacto está completamente funcional.
