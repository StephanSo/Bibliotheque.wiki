BONSOIR LES TELETUBBIES


CREATE TABLE auteur (
	"idAuteur" int4 NOT NULL,
	nom varchar NOT NULL,
	prenom varchar NOT NULL,
	"dateDeNaissance" date NOT NULL,
	"dateDeDeces" date NULL,
	PRIMARY KEY ("idAuteur")
);
create sequence seq_num_auteur;


CREATE TABLE livre (
	"idLivre" int4 NOT NULL,
	titre varchar NOT NULL,
	resume text NOT NULL,
	isbn varchar NOT NULL,
	auteur int4 NOT NULL,
	CONSTRAINT livre_pkey PRIMARY KEY ("idLivre"),
	CONSTRAINT livre_un UNIQUE (isbn),
	CONSTRAINT livre_auteur_fkey FOREIGN KEY (auteur) REFERENCES auteur("idAuteur")
);
create sequence seq_num_livre;


CREATE TABLE genre (
	"idGenre" int4 NOT NULL,
	libelle varchar NOT NULL,
	CONSTRAINT genre_pk PRIMARY KEY ("idGenre")
);
create sequence seq_num_genre;

CREATE TABLE appartenir (
	livre int4 NOT NULL,
	genre int4 NOT NULL,
	CONSTRAINT appartenir_pk PRIMARY KEY (livre,genre),
	CONSTRAINT appartenir_genre_fk FOREIGN KEY (genre) REFERENCES genre("idGenre"),
	CONSTRAINT appartenir_livre_fk FOREIGN KEY (livre) REFERENCES livre("idLivre")
);
CREATE TABLE "user" (
	"idUser" int4 NOT NULL,
	username varchar NULL,
	password varchar NULL,
	PRIMARY KEY ("idUser")
);
create sequence seq_num_user;
CREATE TABLE bibliotecaire(
	"idBibliotecaire" int4 NOT NULL,
	nom varchar NOT NULL,
	prenom varchar NOT NULL,
	PRIMARY KEY ("idBibliotecaire"),
	FOREIGN KEY ("idBibliotecaire") REFERENCES "user"("idUser")
);
CREATE TABLE lecteur(
	idlecteur int4 NOT NULL,
	nom varchar NOT NULL,
	prenom varchar NOT NULL,
	datedenaissance date NOT NULL,
	datepremiereadhesion date NOT NULL,
	datefinadhesion date NULL,
	PRIMARY KEY (idlecteur),
	FOREIGN KEY (idlecteur) REFERENCES "user"("idUser")
);
CREATE SEQUENCE seq_num_lecteur;

CREATE TABLE exemplaire (
	numero int4 NOT NULL,
	statut varchar NOT NULL,
	"dateRetour" date NULL,
	livre int4 NOT NULL,
	lecteur int4 NULL,
	CONSTRAINT exemplaire_pk PRIMARY KEY (livre,numero),
	CONSTRAINT exemplaire_lecteur_fk FOREIGN KEY (lecteur) REFERENCES lecteur(idlecteur),
	CONSTRAINT exemplaire_livre_fk FOREIGN KEY (livre) REFERENCES livre("idLivre")
);

/* Triggers*/

create or replace function creerAuteur(nom varchar, prenom varchar,dateDeNaissance date, dateDeDeces date) returns void
as
$$
begin
	insert into auteur values (nextval('seq_num_auteur'),nom,prenom,dateDeNaissance,dateDeDeces);
end; 
$$
language plpgsql;

select creerAuteur('Bowden','Oliver','1948-10-22',null);
select creerAuteur('Leonard','Erika','1963-03-07',null);
select *  from auteur;

create or replace function creerLivre(titre varchar, resume varchar,isbn varchar, auteur int4) returns void
as
$$
begin
	insert into livre values (nextval('seq_num_livre'),titre,resume,isbn, auteur);
end; 
$$
language plpgsql;

select creerLivre('Assassin''s Creed : Renaissance','En 1476, Ezio Auditore est un jeune fils de banquier vivant à Florence amateur de femmes et de bagarre, en constante rivalité avec Vieri de'' Pazzi. Sa vie tranquille va prendre un cours tragique quand, trahi par le gonfalonnier Uberto Alberti, son père et ses deux frères sont envoyés en prison et condamnés à mort pour trahison. Pour venger sa famille, Ezio va percer les secrets de son père et devenir à son tour un Assassin, un guerrier luttant en secret contre les Templiers, qui complotent pour prendre le pouvoir sur les cités-États d''Italie','9782811207243',1 );
SELECT creerLivre('Assassin''s Creed : Brotherhood ','Je vais me rendre au cœur d’un empire corrompu pour anéantir mes ennemis. Rome n’a pas été construite en un jour et ne sera pas conquise par un seul Assassin. Je suis Ezio Auditore et voici ma Confrérie.','9780241951712',1);
select creerLivre('Assassin''s Creed : La Croisade secrète','Ezio Auditore da Firenze, le Mentor de la Confrérie des Assassins du XVIe siècle, voyage sur la mer Méditerranée jusqu''en Palestine. Pendant le trajet, il passera son temps à lire le journal de Niccolò Polo relatant le récit de la vie du Mentor Altaïr Ibn-La''Ahad.','9782811206529',1);
select creerLivre('Assassin''s Creed : Revelations','"Quand un homme a gagné toutes ses batailles et défait tous ses ennemis, que lui reste-t-il à accomplir? Ezio Auditore doit tirer un trait sur sa vie passée pour trouver des réponses, pour mener à bien sa quête de vérité. Suivez l’ultime périple d’Ezio à travers Constantinople, centre de l''Empire ottoman et marchez sur les traces de son légendaire ancêtre Altaïr Ibn-La''Ahad. Plongez au plus profond d’une quête remplie de découvertes et de révélations."','9782811207922',1);
select creerLivre('Assassin''s Creed : Forsaken','1735 – Londres. Haytham Kenway a appris à manier l''épée depuis qu''il est capable d''en tenir une. Alors, quand des hommes armés attaquent la demeure familiale, assassinent son père et enlèvent sa sœur, Haytham défend son foyer de la seule manière possible: il tue. Après ce drame, un mystérieux tuteur le prend sous son aile et l''entraîne pour faire de lui un assassin redoutable. Consumé par sa soif de vengeance, Haytham se lance dans une véritable vendetta. Il ne se fie à personne et remet en question tout ce qu''il a toujours connu. Conspirations et trahisons l''assailliront de toutes parts tandis qu''il plongera au cœur du conflit séculaire qui oppose les Assassins aux Templiers.','9780718193683',1);
select creerLivre('Assassin''s Creed : Black Flag','C''est l''âge d''or de la piraterie et du Nouveau Monde. Attiré par les promesses de fortune de ces temps troublés, Edward Kenway, fils cabochard d''un marchand de laine, rêve de prendre la mer en quête de gloire. Le jour où la chaumière familiale est attaquée, il juge le moment opportun pour fuir sa vie de misère. Très vite, il devient l''un des plus redoutables pirates de son temps. Mais la convoitise, l''ambition et la traîtrise sévissent dans son sillage et, lorsque Kenway découvre l''existence d''un terrible complot qui menace tout ce qui lui est cher, la vengeance devient son nouveau but. C''est ainsi qu''il va se retrouver propulsé au cœur de la lutte séculaire qui oppose les Assassins et les Templiers.','9782811210823',1);
select creerLivre('Cinquante nuances de Grey','Anastasia Steele accepte de remplacer sa colocataire malade, Katherine, pour interviewer l''homme d''affaires et milliardaire Christian Grey. Jeune PDG séduisant et mystérieux, ce dernier l''intimide. À sa grande surprise, Christian Grey vient la voir au magasin où elle travaille, prétextant des achats. Très attirée par lui, elle se verra rapidement devenir sa soumise. Pour cela un contrat va être rédigé pour permettre de définir les règles de ce jeu dangereux. Cependant, ce contrat devient souvent un sujet tabou et sera changé sans cesse. À mesure que leur relation progresse, la jeune et innocente Ana est confrontée à un tout nouvel univers aux côtés du riche entrepreneur. Christian a cependant une face sombre : il est adepte du BDSM. La jeune femme doit alors décider si elle est prête ou non à entrer dans cet univers.','9782709642521',2);
select *  from livre;


create or replace function creerLecteur(usernam varchar, password varchar,nom varchar,prenom varchar, dateDeNaissance date, dateFinAdhesion date) returns void
as
$$
declare
	nextvale int4;
begin
	select into nextvale nextval('seq_num_user');
	insert into "user" values (nextvale,usernam,password);
	insert into lecteur values (nextvale,nom,prenom,dateDeNaissance, date(now()), dateFinAdhesion);
end; 
$$
language plpgsql;

select creerLecteur('stephansonnois','test','Sonnois','Stéphan','1998-12-10',null);
select creerLecteur('Bernard','Jules','2001-05-25',null);
select * from lecteur;

create or replace function creerExemplaire(statut varchar,dateRetour date, livreP int4, lecteur int4) returns void
as
$$
declare
	compteurExemplaire int4;
begin

	select into compteurExemplaire count(*) from exemplaire where livre=livreP;
	if  compteurExemplaire = 0 then
		compteurExemplaire = 1;
	else
		compteurExemplaire =compteurExemplaire+ 1;
	end if;
	insert into exemplaire values(compteurExemplaire, statut, dateRetour, livreP, lecteur);
end;
$$
language plpgsql;

select creerExemplaire('Libre',null, 7, null);
select * from exemplaire;

create or replace function creerGenre(libelle varchar) returns void
as
$$
begin
	insert into genre values(nextval('seq_num_genre'),libelle);
end; 
$$
language plpgsql;

select creerGenre('Fiction Historique');
select creerGenre('Adulte');
select * from genre;


create or replace function ajoutGenreLivre(livre int4, genre int4) returns void
as 
$$
begin
	insert into appartenir values(livre,genre);
end;
$$
language plpgsql;

select ajoutGenreLivre(7,2);
select * from appartenir;

create or replace function rendreLivre(lecteurP int4,livreP int4, numeroP int4) returns void
as
$$
begin
	update exemplaire set lecteur = null, "dateRetour"= null, statut='Libre' where livre = livreP and numero = numeroP;
end; 
$$
language plpgsql;

select rendreLivre(1,1,1);
select * from exemplaire;

create or replace function faireEmprunt(lecteurP int4, livreP int4, numeroP int4) returns void
as
$$
begin
	update exemplaire set lecteur = lecteurp,"dateRetour" =date(now()+interval '3 week'),statut = 'Emprunté' where (livre = livreP and numero = numeroP);
end ;
$$
language plpgsql;

select faireEmprunt(1,7,1);
select * from exemplaire;


create or replace function faireEmprunt() returns trigger 
as 
$$
declare 
	compteurEmprunt int4;
	compteurLivre int4;
	Emprunt exemplaire%rowtype;
	ageLecteur int4;
	genreLivre varchar;
begin
	select into compteurEmprunt count(*) from exemplaire where lecteur = new.lecteur;
	if compteurEmprunt >=5 then
		raise exception 'Le lecteur ne peut pas emprunter plus de 5 livres';
	end if;
	select into compteurLivre count(*) from exemplaire where lecteur = new.lecteur and livre = new.livre;
	if compteurLivre >=1 then 
		raise exception 'Le lecteur ne peut pas emprunter deux fois le meme livre';
	end if;
	for Emprunt in select * from exemplaire where lecteur = new.lecteur loop
		if Emprunt."dateRetour" < date(now()) then 
			raise exception 'Le lecteur a un livre non-rendu et en retard';
		end if;
	end loop;
	select into genreLivre genre.libelle from genre inner join appartenir on "idGenre"=appartenir.genre inner join livre on appartenir.livre = livre."idLivre" where livre."idLivre"=new.livre;
	select into ageLecteur extract(year from age(lecteur.datedenaissance)) from lecteur where lecteur.idlecteur = new.lecteur;
	if genreLivre ='Adulte' then 
		if ageLecteur < 18 then
			raise exception 'Le lecteur doit avoir 18 ans pour se livre';
		end if;
	end if;
return new;
end ;
$$
language plpgsql;

create trigger trigBeforeEmprunt before update on exemplaire
for each row
execute procedure faireEmprunt();

create or replace function verifLivre() returns trigger 
as
$$
declare
	nbChar int4;
begin
	select into nbChar length(new.isbn);
	if nbChar <> 13 then
		raise exception 'L''isbn ne comporte pas 13 chiffre';
	end if;
	return new;
end; 
$$
language plpgsql;

create trigger trigBeforeInsertLivre before insert on livre
for each row 
execute procedure verifLivre();


create or replace function verifAuteur() returns trigger 
as
$$
begin
	new.nom = initcap(new.nom);
	new.prenom = initcap(new.prenom);
	return new;
end;
$$
language plpgsql;

create trigger trigBefInsertAuteur before insert on auteur
for each row
execute procedure verifAuteur();

create or replace function verifLecteur() returns trigger
as 
$$
begin
	new.nom = initicap(new.nom);
	new.prenom = initcap(new.prenom);
	return new;
end; 
$$
language plpgsql;

create trigger trigBefInsertLecteur before insert on lecteur
for each row
execute procedure verifLecteur();




