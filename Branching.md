<h1 align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Git Icon" width="40" height="40"> GITFLOW - MiCoachFit</h1>
<p>Durante el desarrollo de nuestro proyecto estaremos utilizando una <strong>variación simplificada del flujo de trabajo Gitflow</strong>, ya que no usaremos la rama <code inline="">Hotfix</code>.</p>
<p>Nos enfocaremos en <strong>tres niveles de trabajo</strong>, comenzando desde la rama <code inline="">main</code>.</p>
<hr>
<h2>🔹 Primer nivel: Rama <code inline="">main</code></h2>
<p>La rama <code inline="">main</code> representa la <strong>versión estable y de producción</strong> del proyecto.</p>
<blockquote>
<p>⚠️ <strong>Importante:</strong> Solo se actualiza al final de cada ciclo de release.</p>
</blockquote>
<hr>
<h2>🔹 Segundo nivel: Rama <code inline="">develop</code></h2>
<p>La rama <code inline="">develop</code> es la rama base donde se integran todas las tareas en desarrollo.</p>
<ul>
<li>
<p>Se crea al iniciar el desarrollo.</p>
</li>
<li>
<p>Debemos <strong>asegurarnos de no estar posicionados en <code inline="">main</code></strong> antes de comenzar cualquier tarea.</p>
</li>
<li>
<p>Aquí es donde nos posicionamos para crear nuestras ramas personales.</p>
</li>
</ul>
<hr>
<h2>🔹 Tercer nivel: Ramas personales de desarrollo</h2>
<p>Desde <code inline="">develop</code>, cada integrante del equipo <strong>creará su propia rama</strong> de trabajo personal.</p>
<p>Ejemplo de nomenclatura:<br>
<code inline="">dev/dev-ej</code> o simplemente <code inline="">dev-ej</code></p>
<ul>
<li>
<p>Aquí cada desarrollador trabajará su <strong>feature o tarea asignada</strong>.</p>
</li>
<li>
<p>Solo se realiza un <strong>merge a <code inline="">develop</code> cuando la tarea esté finalizada y probada</strong>.<br>
Es decir, solo cuando todos los criterios de aceptación y la Definition of Done estén satisfechos, se podrá considerar la tarea "completada".</p>
</li>
</ul>
<hr>
<h2 align="center">🌳 Resumen del Branching</h2>

<div align="center">

Rama | Descripción
-- | --
main | Versión estable (producción). Solo se actualiza con releases.
develop | Rama de integración continua. Base para las ramas de desarrolladores.
dev/[nombre] | Rama de trabajo personal para el desarrollo de tareas.

</div>
<hr>
<h2>🔧 Ramas de desarrolladores</h2>
<ul>
<li>
<p><strong>Nomenclatura:</strong> <code inline="">dev/[nombre-usuario]</code><br>
Ejemplo: <code inline="">dev/cosme-fulanito</code></p>
</li>
<li>
<p><strong>Origen:</strong> Siempre desde <code inline="">develop</code>.</p>
</li>
<li>
<p><strong>Propósito:</strong> Trabajo individual y diario.</p>
</li>
<li>
<p><strong>Sincronización:</strong> Frecuente con <code inline="">develop</code>.</p>
</li>
</ul>
<hr>
<h2 align="center">📌 Reglas clave</h2>
<h3>🔁 Sincronización frecuente</h3>
<blockquote>
<p>Ejecutar <code inline="">git pull origin develop</code> al menos una vez al día para evitar conflictos.</p>
</blockquote>
<h3>📤 Push diario</h3>
<blockquote>
<p>Subir tus avances cada día, incluso si no terminaste la tarea.</p>
</blockquote>
<h3>🔀 Merge a <code inline="">develop</code></h3>
<blockquote>
<p>Solo cuando la funcionalidad esté completa y testeada.<br>
Realizarlo mediante un <strong>Pull Request (PR)</strong>.</p>
</blockquote>
<hr>