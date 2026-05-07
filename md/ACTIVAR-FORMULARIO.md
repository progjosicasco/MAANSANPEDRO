# ⚡ ACTIVAR FORMULARIO DE EMAIL - GUÍA RÁPIDA (5 minutos)

## ✅ Lo que ya está listo:

- ✓ Formulario completo
- ✓ Campos: Nombre (Josias), Teléfono (3329532281), Empresa (Nort IT), Email, Tipo de Problema, Mensaje
- ✓ Validaciones
- ✓ Estilos
- ✓ Configurado para enviar a **josycasco@gmail.com**

## 🎯 Falta 1 sola cosa: Tu Access Key

---

## 📝 Paso 1: Registrate en Web3Forms (2 min)

1. Abre: https://www.web3forms.com/
2. Click en "Sign Up" (arriba a la derecha)
3. Completa:
   - Email: **josycasco@gmail.com**
   - Contraseña: La que quieras
   - Click "Sign Up"

---

## ✉️ Paso 2: Verifica tu email (1 min)

1. Ve a tu bandeja de **josycasco@gmail.com**
2. Busca email de Web3Forms
3. Click en "Verify Email"
4. Espera a que se confirme (te llevará a su sitio)

---

## 🔑 Paso 3: Obtén tu Access Key (1 min)

1. Ve a https://www.web3forms.com/dashboard
2. Login con tu cuenta
3. Busca en el dashboard un botón/sección que diga:
   - "API Keys"
   - "Integration"  
   - "Access Key"
4. **Copia la clave** (es una cadena larga de caracteres)

### Ejemplos de cómo se ve:
```
Algo como esto:
5e5302d1-d5b3-4e2f-ad4e-8c9f3e2d4c1a
o
abc123def456ghijklmnop
```

---

## 📄 Paso 4: Actualiza el HTML (1 min)

### En tu archivo `index.html`:

**BUSCA esta línea (aproximadamente en línea 1215):**
```html
<input type="hidden" name="access_key" value="5e5302d1-d5b3-4e2f-ad4e-8c9f3e2d4c1a" />
```

**REEMPLAZA el valor (entre las comillas):**
```html
<input type="hidden" name="access_key" value="[PEGA_TU_ACCESS_KEY_AQUI]" />
```

### Ejemplo completo:
**Antes:**
```html
<input type="hidden" name="access_key" value="5e5302d1-d5b3-4e2f-ad4e-8c9f3e2d4c1a" />
```

**Después (reemplazando con tu clave real):**
```html
<input type="hidden" name="access_key" value="abc123def456ghi789jkl" />
```

---

## 💾 Paso 5: Guarda el archivo

Presiona: **Ctrl + S** (o Cmd + S en Mac)

---

## ✅ ¡LISTO! 

Tu formulario ahora:
- Recibe consultas en **josycasco@gmail.com**
- Pre-rellena: Nombre (Josias), Teléfono (3329532281), Empresa (Nort IT)
- Permite que el visitante escriba: Email, Tipo de Problema, Mensaje
- Todo se envía de forma segura

---

## 🧪 Prueba Rápida

1. Abre tu sitio
2. Ve a la página de Contacto
3. Rellena el formulario (el email lo escribes vos)
4. Click en "Enviar Mensaje"
5. Deberías recibir el email en **josycasco@gmail.com** en menos de 1 minuto

---

## 🆘 Si no funciona:

### Error 1: "Error al enviar"
→ Verifica que copiaste correctamente el Access Key (sin espacios extras)

### Error 2: No llega el email
→ Verifica en la bandeja de SPAM/Promotions en Gmail
→ Agrega como contacto seguro

### Error 3: La página dice "Mensaje enviado" pero no llega nada
→ Aún no has configurado el Access Key correctamente
→ Repite los pasos 1-4

### Si aún hay problemas:
→ Lee los documentos en la carpeta:
   - INSTRUCCIONES-FORMULARIO.md
   - GUIA-FORMULARIO.md
   - RESUMEN-CAMBIOS.md

---

## 📞 Data que Recibirás

Cada email que llegue a **josycasco@gmail.com** tendrá:

```
Nombre: Josias
Email: [El que escribió el visitante]
Teléfono: 3329532281
Empresa: Nort IT
Tipo de Problema: [Lo que seleccionó]
Mensaje: [Lo que escribió]
```

---

## 🎯 Resumen

| Paso | Acción | Tiempo |
|------|--------|--------|
| 1 | Registrate en Web3Forms | 2 min |
| 2 | Verifica email | 1 min |
| 3 | Obtén Access Key | 1 min |
| 4 | Actualiza HTML | 1 min |
| 5 | Guarda archivo | 30 seg |
| **TOTAL** | | **5-6 min** |

---

## ✨ ¿Qué incluye tu formulario?

- ✅ Nombre: **Josias** (pre-llenado)
- ✅ Teléfono: **3329532281** (pre-llenado)
- ✅ Empresa: **Nort IT** (pre-llenado)
- ✅ Email: Campo del visitante
- ✅ Tipo de problema: 7 opciones
- ✅ Mensaje: Campo de texto libre
- ✅ Envío a: **josycasco@gmail.com**

---

**¡Eso es todo! Dentro de 5-6 minutos tu formulario estará totalmente funcional.** 🚀
