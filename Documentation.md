## IEEE-830
Se adjunta el estándar IEEE830 correspondiente al [Proyecto A.M.P.A - Aplicación móvil 2023](https://drive.google.com/file/d/1OxrwSgqDKnZFAPPx50MMRYh7M3jpHuND/view?usp=drive_link)
 

## Casos de Uso
Se adjunta el archivo con la documentación correspondiente a los casos de uso:
[Casos de uso Aplicacion movil A.M.P.A. 2023.pdf](https://github.com/NahuelPardo89/AplicacionesMoviles/files/12721414/Casos.de.uso.Aplicacion.movil.A.M.P.A.2023.pdf)


## Diagrama de clases


![image](https://github.com/NahuelPardo89/AplicacionesMoviles/assets/106750741/d4671c10-e855-4ad7-be37-1c6fc75bae70)




## DER - Modelo relacional
![image](https://github.com/NahuelPardo89/AplicacionesMoviles/assets/106750741/b1515ad5-a6e2-4d6a-930b-9262081304b6)


## Script SQL

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
USE `mydb` ;

-- -----------------------------------------------------
-- Table `mydb`.`User`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`User` (
  `idUser` INT NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(45) NOT NULL,
  `password` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`idUser`),
  UNIQUE INDEX `email_UNIQUE` (`email` ASC) VISIBLE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`UserProfile`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`UserProfile` (
  `User_idUser` INT NOT NULL,
  `nombre` VARCHAR(60) NULL,
  `apellido` VARCHAR(45) NULL,
  `dni` INT NULL,
  `isactive` TINYINT NULL,
  `imgPerfil` LONGBLOB NULL,
  PRIMARY KEY (`User_idUser`),
  UNIQUE INDEX `dni_UNIQUE` (`dni` ASC) VISIBLE,
  INDEX `fk_UserProfile_User_idx` (`User_idUser` ASC) VISIBLE,
  CONSTRAINT `fk_UserProfile_User`
    FOREIGN KEY (`User_idUser`)
    REFERENCES `mydb`.`User` (`idUser`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`Torneos`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`Torneos` (
  `idTorneos` INT NOT NULL,
  `titulo` VARCHAR(45) NULL,
  `descripcion` VARCHAR(250) NULL,
  `costo` INT NULL,
  `img` LONGBLOB NULL,
  PRIMARY KEY (`idTorneos`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`InscripcionTorneo`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`InscripcionTorneo` (
  `idInscripcionTorneo` INT NOT NULL,
  `Torneos_idTorneos` INT NOT NULL,
  `UserProfile_User_idUser` INT NOT NULL,
  PRIMARY KEY (`idInscripcionTorneo`),
  INDEX `fk_InscripcionTorneo_Torneos1_idx` (`Torneos_idTorneos` ASC) VISIBLE,
  INDEX `fk_InscripcionTorneo_UserProfile1_idx` (`UserProfile_User_idUser` ASC) VISIBLE,
  CONSTRAINT `fk_InscripcionTorneo_Torneos1`
    FOREIGN KEY (`Torneos_idTorneos`)
    REFERENCES `mydb`.`Torneos` (`idTorneos`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_InscripcionTorneo_UserProfile1`
    FOREIGN KEY (`UserProfile_User_idUser`)
    REFERENCES `mydb`.`UserProfile` (`User_idUser`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`Instalacion`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`Instalacion` (
  `idInstalacion` INT NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(45) NULL,
  `foto` LONGBLOB NULL,
  `costo` INT NULL,
  PRIMARY KEY (`idInstalacion`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`Reserva`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`Reserva` (
  `idReserva` INT NOT NULL,
  `Instalacion_idInstalacion` INT NOT NULL,
  `UserProfile_User_idUser` INT NOT NULL,
  PRIMARY KEY (`idReserva`),
  INDEX `fk_Reserva_Instalacion1_idx` (`Instalacion_idInstalacion` ASC) VISIBLE,
  INDEX `fk_Reserva_UserProfile1_idx` (`UserProfile_User_idUser` ASC) VISIBLE,
  CONSTRAINT `fk_Reserva_Instalacion1`
    FOREIGN KEY (`Instalacion_idInstalacion`)
    REFERENCES `mydb`.`Instalacion` (`idInstalacion`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Reserva_UserProfile1`
    FOREIGN KEY (`UserProfile_User_idUser`)
    REFERENCES `mydb`.`UserProfile` (`User_idUser`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`Rutina`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`Rutina` (
  `idRutina` INT NOT NULL,
  `nombre` VARCHAR(45) NULL,
  `descripcion` VARCHAR(45) NULL,
  `imgPreview` LONGBLOB NULL,
  `videourl` VARCHAR(200) NULL)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
