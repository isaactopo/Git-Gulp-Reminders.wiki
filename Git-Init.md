## Recordar 💡

 ##### Afegir nous plugins

    ➡ git submodule add https://github.com/user/kirby-plugin.git site/plugins/plugin-name

##### Esborrar submòduls

    ➡ git submodule deinit <path_to_submodule>
    ➡ git rm <path_to_submodule>
    ➡ git commit-m "Removed submodule "
    ➡ rm -rf .git/modules/<path_to_submodule>

##### Update submòduls

    ➡ cd your/project/root
    ➡ git submodule foreach git checkout master
    ➡ git submodule foreach git pull
    ➡ git commit -am "Update submodules"
    ➡ git submodule update --init --recursive

##### Update només un mòdul, ex: kirby

	# change into the submodule
	➡ cd kirby

	# update to the latest version
	➡ git checkout master   # [1]
	➡ git pull              # [2]


##### Solucionar Merge Conflicts (ex: al fer update del submòdul de Kirby)

	➡ git mergetool
	- Preguntarà per quines versions vols que siguin les bones local/remote
	- després ➡ git commit -am “Kirby Updated”
	- ➡ git pull
	- Voilà

##### Sobre-escriure tot el projecte local amb el que hi ha en el remote:

	git fetch --all
	git reset --hard origin/master

https://stackoverflow.com/questions/1125968/how-do-i-force-git-pull-to-overwrite-local-files

##### Eliminar origin:

 	➡ git remote rm origin      

##### Afegir Origin(crear origin empty des de Github):

	➡ git remote add origin https://github.com/isaactopo/genea.git

##### Permisos

    # canvi Owner
    ➡ chown -R iClons:staff .

    # Canvi totes les carpetes a 755 en recursiu
    ➡ find . -type d -print0 | xargs -0 chmod -R 0755

    # Canvi tots els arxius a 0644 en recursiu
    ➡ find . -type f -print0 | xargs -0 chmod -R 0644

	# Set the core.fileMode configuration property to false. You can do this easily with this command:
	➡ git config core.fileMode false

* * *