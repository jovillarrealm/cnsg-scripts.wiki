## Instalar fastANI con conda

Después de estrellar la cabeza contra los package managers de CentOS 7 despues de alcanzar EOL, a menos que quiera perder la sanidad moviendo versiones de libc y retrasar mucho el entorno, 
Si toca instalar conda, seguir https://conda.io/projects/conda/en/latest/user-guide/install/index.html
y ya con eso activado, toca crear y activar un entorno con fastANI ()

    conda create -n nombre_entorno -c conda-forge -c bioconda fastani
    conda activate nombre_entorno
    fastANI -h

## Instalar Dashing2

Dashing2 viene precompilado para diferentes CPUs con diferentes extensiones. No toca sino descargar la versión adecuada para la CPU desde [el github.](https://github.com/dnbaker/dashing2-binaries)

Uno sabe que es la versión adecuada si la CPU tiene las extensiones que aparecen descritas ahí en el github. Si uno no sabe las extensiones de la CPU, puede usar grep o algo para buscarlas desde `lscpu`.

    lscpu | grep -EI 'sse2|avx|avx2|avx512F|avx512BW' 

Por ejemplo, el entorno de pruebas tiene las extensiones más viejas de sse2 y avx, por lo que la versión descargada de dashing2 termina en _savx

## Instalar tmux porque manejar tantas cosas a la vez

Si estoy corriendo dos cosas a la vez, y son desde dos entornos de conda y quiero seguir haciendo cosas pero poder estar pendiente de las cosas que dejé corriendo y tampoco me quiero complicar tanto la vida, uso tmux.

    sudo yum install tmux

y me dejan en paz.

Uno consigue un cheatsheet de tmux, como el de opensource, y empieza a abrir panes.
[osdc_cheatsheet-tmux-2021.6.25.pdf](https://github.com/user-attachments/files/16601419/osdc_cheatsheet-tmux-2021.6.25.pdf)
