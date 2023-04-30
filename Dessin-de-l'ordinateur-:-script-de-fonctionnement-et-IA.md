Looknote est la fonction permettant a l'ordinateur de faire son dessin 

     *whenIReceiveLooknote()

elle utilise une boucle qui crée les traits du dessin ici : 

    for (let i = 0; i < 10; i++) {
      yield* this.glide(0.1, this.random(-200, 200), this.random(-200, 200));
      this.stage.vars.jaime += this.random(-1, 3);
      this.stage.vars.jeNaimePas += this.random(-1, 2);
      this.stage.vars.vues =
        this.toNumber(this.stage.vars.jeNaimePas) +
        this.toNumber(this.stage.vars.jaime);
      yield;
    }

vous pouvez customiser cette boucle pour modifier le système de dessin par ordinateur.