# Política de Privacidade / Privacy Policy / Política de Privacidad

**Aplicativo / App / Aplicación:** Material Dourado 3D · Base Ten Blocks 3D · Bloques Multibase 3D  
**Pacotes / Packages / Paquetes:** `com.ecioferreira.materialdourado` · `com.ecioferreira.materialdourado.edu` · Versão Web  
**Responsável / Controller / Responsable:** ECIO SOARES FERREIRA  
**Contato de Privacidade / Privacy Contact / Contacto de Privacidad:** eciosf@gmail.com  
**Última atualização / Last updated / Última actualización:** 29/11/2026  

Sumário / Contents / Índice:
- [🇧🇷 Português (`pt-BR`)](#portugues-pt-br)
- [🇺🇸 English (`en`)](#english-en)
- [🇪🇸 Español (`es`)](#espanol-es)

---

<a id="portugues-pt-br"></a>
## Português (`pt-BR`) — Política de Privacidade

### 1. Resumo Direto: Não Coletamos Dados
O aplicativo **Material Dourado 3D** (incluindo a versão Android padrão, a edição **Material Dourado 3D Escola** e a versão **Web**), mantido por **ECIO SOARES FERREIRA**, foi projetado especialmente para crianças, famílias e salas de aula em conformidade com a **LGPD** (Lei nº 13.709/2018, Art. 9º, 14 e 41), a **COPPA** (*Children's Online Privacy Protection Act*), o **GDPR-K** e a **Política para Famílias do Google Play (*Google Play Families Policy*)**.

**Nós não coletamos, não transmitimos, não armazenamos em servidores próprios ou de terceiros, não vendemos e não compartilhamos nenhum dado pessoal de crianças, alunos, pais ou professores.**

### 2. Ausência de Anúncios, Rastreadores e Análise de Uso
- **Zero anúncios:** o aplicativo não exibe publicidade de nenhum tipo e não solicita o identificador de publicidade do Android (`com.google.android.gms.permission.AD_ID`).
- **Zero SDKs de rastreamento ou telemetria:** não utilizamos Google Analytics, Firebase Analytics, Crashlytics nem redes sociais embutidas.
- **Sem cadastro ou login:** o aplicativo funciona sem conta de usuário no app, sem pedir nome, e-mail, idade, foto, microfone, câmera, contatos ou localização.

### 3. Dados Salvos Apenas no Próprio Aparelho e Síntese de Voz
Para lembrar as preferências visuais e as lições já concluídas, o aplicativo grava apenas arquivos locais no armazenamento privado do próprio dispositivo (ou no `IndexedDB` local do navegador, na versão Web):
- preferências de acessibilidade e idioma (`pt_BR`, `en` ou `es`), som e contraste (`user://settings.cfg`);
- marcação local de quais lições guiadas foram concluídas (`user://progress.cfg`);
- confirmação local do desbloqueio da Versão Pro (`user://license.cfg`), protegida localmente por um hash calculado apenas no próprio aparelho a partir de um identificador local do sistema (`OS.get_unique_id()`), que **jamais é enviado ou transmitido**, com backup automático em nuvem desativado no Android (`android:allowBackup="false"`).

Esses arquivos nunca saem do aparelho e são apagados automaticamente ao desinstalar o aplicativo (ou ao limpar os dados do site no navegador).

**Narração por voz:** a leitura em voz alta de números e enunciados utiliza o sintetizador de voz nativo do sistema operacional ou a API padrão `speechSynthesis` do navegador Web. Em alguns navegadores, vozes fornecidas pelo fabricante do navegador podem processar o texto matemático falado em servidores do próprio navegador; nenhum dado pessoal do aluno é enviado por nós.

### 4. Compras no Aplicativo e Trava Parental
- Na versão Android distribuída pela Google Play (`com.ecioferreira.materialdourado`), há uma única opção opcional de compra não consumível (`pro_unlock`) para liberar a Versão Pro completa. O processamento financeiro ocorre integralmente nos servidores seguros da **Google Play Billing**; o desenvolvedor jamais tem acesso a cartões de crédito, CPF, endereço ou dados bancários.
- Na edição **Escola** (`com.ecioferreira.materialdourado.edu`) e na versão **Web**, não existe nenhum botão nem fluxo de compra no aplicativo.
- **Trava parental obrigatória:** antes de abrir a tela de compra da Google Play e antes de abrir qualquer link externo (como esta Política de Privacidade ou o site informativo do projeto), o aplicativo apresenta uma verificação matemática voltada a adultos com limite de tentativas e tempo de espera de 45 segundos após erros.

### 5. Permissões do Android
- **Edição Google Play (`Android Gradle`):** solicita exclusivamente `com.android.vending.BILLING`, `android.permission.INTERNET` e `android.permission.ACCESS_NETWORK_STATE`, utilizadas unicamente pela biblioteca oficial *Google Play Billing* para processar e restaurar a compra única da Versão Pro (além da autoproteção interna `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` do AndroidX). O aplicativo continua funcionando normalmente quando o aparelho está sem internet (*offline*).
- **Edição Escola (`Android Edu`):** não solicita nenhuma permissão do Android.

### 6. Controlador / Responsável e Canal de Contato
- **Responsável / Controlador:** ECIO SOARES FERREIRA
- **E-mail para dúvidas de privacidade e suporte:** eciosf@gmail.com

Eventuais atualizações desta política serão publicadas neste mesmo endereço mantendo o compromisso integral de zero coleta de dados infantis.

---

<a id="english-en"></a>
## English (`en`) — Privacy Policy

### 1. Plain Summary: We Do Not Collect Any Data
**Base Ten Blocks 3D** (*Material Dourado 3D*, including the standard Android app, the **School Edition**, and the **Web** version), published by **ECIO SOARES FERREIRA**, is designed for children, families, and classrooms in full compliance with **COPPA** (*Children's Online Privacy Protection Act*), **GDPR-K**, Brazil's **LGPD**, and the **Google Play Families Policy**.

**We do not collect, transmit, store on external servers, sell, or share any personal information from children, students, parents, or teachers.**

### 2. Zero Ads, Zero Trackers, Zero Analytics
- **No advertising:** the app displays zero third-party or contextual ads and does not request the Android Advertising ID (`com.google.android.gms.permission.AD_ID`).
- **No analytics or telemetry SDKs:** we do not include Google Analytics, Firebase, Crashlytics, or social media SDKs.
- **No sign-up or login:** the app requires no account and never asks for names, email addresses, age, photos, camera, microphone, contacts, or location.

### 3. Local On-Device Storage Only and Text-to-Speech
To remember visual preferences and completed lessons, the app stores small configuration files exclusively inside the device's private sandboxed storage (or the browser's local `IndexedDB` on the Web version):
- language (`pt_BR`, `en`, `es`), audio, and accessibility settings (`user://settings.cfg`);
- local checkmarks for completed guided lessons (`user://progress.cfg`);
- local entitlement cache for the one-time Pro unlock (`user://license.cfg`), protected on-device using a hash computed locally from a system device identifier (`OS.get_unique_id()`) that **never leaves the device**, with cloud auto-backup disabled on Android (`android:allowBackup="false"`).

These files never leave the user's device and are permanently deleted when the app is uninstalled (or when site data is cleared in the browser).

**Spoken narration:** read-aloud numbers and prompts use the operating system's built-in text-to-speech engine or the browser's standard `speechSynthesis` API. Depending on the user's browser, certain browser-provided voices may process spoken math prompts through the browser vendor's own speech service; zero student personal data is sent by us.

### 4. In-App Purchases and Parental Gate
- On the Google Play edition (`com.ecioferreira.materialdourado`), a single optional non-consumable in-app purchase (`pro_unlock`) unlocks the full Pro Version. Payment processing is handled entirely by **Google Play Billing**; we never receive or access payment cards, billing addresses, or financial details.
- The **School Edition** (`com.ecioferreira.materialdourado.edu`) and the **Web** version have zero in-app purchase buttons or purchase flows.
- **Mandatory Parental Gate:** before initiating a purchase flow and before opening any external link (such as this Privacy Policy or the official project website), the app requires solving an adult multiplication verification with attempt limits and a 45-second cooldown timer.

### 5. Android Permissions
- **Google Play Edition (`Android Gradle`):** requests only `com.android.vending.BILLING`, `android.permission.INTERNET`, and `android.permission.ACCESS_NETWORK_STATE`, strictly required by the official *Google Play Billing* library to process and restore the one-time Pro purchase (plus AndroidX's internal `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` self-protection). The app works seamlessly offline.
- **School Edition (`Android Edu`):** requests zero Android permissions.

### 6. Developer / Data Controller and Contact
- **Developer / Controller:** ECIO SOARES FERREIRA
- **Privacy & Support Email:** eciosf@gmail.com

Any updates to this policy will be published at this same URL while preserving our strict zero-data-collection commitment.

---

<a id="espanol-es"></a>
## Español (`es`) — Política de Privacidad

### 1. Resumen Directo: No Recopilamos Datos
La aplicación **Bloques Multibase 3D** (*Material Dourado 3D*, incluidas la edición estándar para Android, la edición **Escuela** y la versión **Web**), publicada por **ECIO SOARES FERREIRA**, ha sido diseñada para niños, familias y aulas cumpliendo íntegramente con **COPPA**, **GDPR-K**, **LGPD** y la **Política para Familias de Google Play (*Google Play Families Policy*)**.

**No recopilamos, no transmitimos, no almacenamos en servidores externos, no vendemos ni compartimos ningún dato personal de niños, estudiantes, padres o docentes.**

### 2. Sin Anuncios, Sin Rastreadores y Sin Analíticas
- **Cero publicidad:** la aplicación no muestra anuncios de ningún tipo y no solicita el identificador publicitario de Android (`com.google.android.gms.permission.AD_ID`).
- **Cero SDK de seguimiento o telemetría:** no integramos Google Analytics, Firebase, Crashlytics ni redes sociales.
- **Sin registro ni inicio de sesión:** la aplicación funciona sin cuentas de usuario y jamás solicita nombre, correo electrónico, edad, fotos, cámara, micrófono, contactos ni ubicación.

### 3. Almacenamiento Exclusivamente Local y Síntesis de Voz
Para recordar las preferencias visuales y las lecciones completadas, la aplicación guarda únicamente pequeños archivos de configuración en el almacenamiento privado del propio dispositivo (o en `IndexedDB` local del navegador en la versión Web):
- ajustes de idioma (`pt_BR`, `en`, `es`), sonido y accesibilidad (`user://settings.cfg`);
- progreso local de lecciones guiadas completadas (`user://progress.cfg`);
- confirmación local del desbloqueo de la Versión Pro (`user://license.cfg`), protegida localmente mediante un hash calculado únicamente en el propio dispositivo a partir de un identificador local del sistema (`OS.get_unique_id()`) que **jamás se envía ni transmite**, con copia de seguridad en la nube desactivada en Android (`android:allowBackup="false"`).

Estos archivos nunca salen del dispositivo y se eliminan automáticamente al desinstalar la aplicación (o al borrar los datos del navegador).

**Narración por voz:** la lectura en voz alta de números y consignas utiliza la voz del sistema operativo o la API estándar `speechSynthesis` del navegador. En algunos navegadores, determinadas voces del fabricante del navegador pueden procesar las frases matemáticas habladas en servidores del propio navegador; ningún dato personal del estudiante es enviado por nosotros.

### 4. Compras Integradas y Control Parental
- En la edición de Google Play (`com.ecioferreira.materialdourado`), existe una única compra integrada opcional y no consumible (`pro_unlock`) para desbloquear la Versión Pro completa. El pago es procesado íntegramente por **Google Play Billing**; el desarrollador nunca recibe ni accede a tarjetas bancarias, direcciones ni datos financieros.
- La edición **Escuela** (`com.ecioferreira.materialdourado.edu`) y la versión **Web** no tienen ningún botón ni flujo de compra integrada.
- **Control parental obligatorio:** antes de abrir la pantalla de compra de Google Play y antes de abrir cualquier enlace externo (como esta Política de Privacidad o el sitio web oficial), la aplicación exige resolver una verificación de multiplicación para adultos con límite de intentos y espera de 45 segundos tras errores.

### 5. Permisos de Android
- **Edición Google Play (`Android Gradle`):** solicita únicamente `com.android.vending.BILLING`, `android.permission.INTERNET` y `android.permission.ACCESS_NETWORK_STATE`, requeridos exclusivamente por la biblioteca oficial *Google Play Billing* para procesar y restaurar la compra única Pro (además del autopermiso interno `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` de AndroidX). La aplicación funciona perfectamente sin conexión (*offline*).
- **Edición Escuela (`Android Edu`):** no solicita ningún permiso de Android.

### 6. Responsable y Contacto de Privacidad
- **Desarrollador / Responsable:** ECIO SOARES FERREIRA
- **Correo electrónico de privacidad y soporte:** eciosf@gmail.com

Cualquier actualización de esta política se publicará en esta misma dirección manteniendo nuestro compromiso absoluto de cero recolección de datos infantiles.
