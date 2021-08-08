Enter into the server with ssh command as always we do.

Execute mysqldump -uroot -pgams2020 gams > backup[#number].sql

Exit from the server

Open a new terminal and copy the sql file into your local with the command scp -P 9024 grupoutn@gams.frsfco.utn.edu.ar:/home/grupoutn/backup5.sql Documentos


