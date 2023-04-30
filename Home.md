Bienvenue sur le wiki !

utilisation simple avec node webkit ou serveur http : 


      import project from "./index.js";

      project.attach("#project");

      document.querySelector("#greenFlag").addEventListener("click", () => {
        project.greenFlag();
      });

      // Autoplay
      project.greenFlag();
