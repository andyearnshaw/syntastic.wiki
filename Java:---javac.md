Maintainers:
* Jochen Keil <jochen.keil@gmail.com>
* Dmitry Geurkov <d.geurkov@gmail.com>

## Checker options:
<dl>
<dt>g:syntastic_java_javac_executable (Default: 'javac')</dt>
<dd>Java compiler executable used for checking file</dd>
<dt>g:syntastic_java_maven_executable (Default: 'mvn')</dt>
<dd>Maven executable used for loading <b>maven</b> project classpath</dd>
<dt>g:syntastic_java_javac_options (Default: '-Xlint')</dt>
<dd><b>javac</b> options</dd>
<dt>g:syntastic_java_javac_classpath (Default: '')</dt>
<dd><b>javac</b> classpath; it can be changed by running the <code>SyntasticJavacEditClasspath</code> command</dd>
<dt>g:syntastic_java_javac_delete_output (Default: 1)</dt>
<dd>if set, the checker will delete the <code>.class</code> file created by <b>javac</b></dd>
<dt>g:syntastic_java_javac_temp_dir (Default: set automatically based on OS)</dt>
<dd>temporary directory used for <code>.class</code> file output; this directory is automatically cleaned after running the checker</dd>
<dt>g:syntastic_java_javac_autoload_maven_classpath (Default: 1)</dt>
<dd>if enabled, and a file <code>pom.xml</code> is found in the current working directory, <b>maven</b> is used to load <b>maven</b> project's classpath</dd>
<dt>g:syntastic_java_javac_config_file_enabled (Default: 0)</dt>
<dd>if enabled, a file <code>.syntastic_javac_config</code> containing the classpath is created in the current working directory; you can edit this file using the <code>SyntasticJavacEditClasspath</code> command (the change will take effect next time you run the checker in the current directory)</dd>
<dt>g:syntastic_java_javac_config_file (Default: '.syntastic_javac_config')</dt>
<dd>name of the configuration file used by <b>javac</b> (you probably don't need to change this)</dd>
</dl>
