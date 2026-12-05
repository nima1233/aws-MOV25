# Nordvik Fastigheter AB

**Nima Kamali**

**AWS V49**

**REPO**    
https://github.com/nima1233/aws-MOV25

## Planering
Denna lösning planerades utifrån Nordviks behov av en skalbar, robust, säker och centralt övervakad IT miljö. För att uppnå hög tillgänglighet placeras EC2 instanser, RDS och EFS över två Availability Zones med stöd för Multi-AZ.
Databasen är placerad i privata subnät och är inte direkt nåbar från internet. Backups av både databasen och filerna lagras separat i S3. Miljön är uppbyggd för att fortsätta fungera även om en enskild EC2 instans eller en hel Availability Zone faller bort. CloudWatch används för central övervakning och larm skickas till driftpersonalen när problem upptäcks. Lösningen ska även hålla sig inom Nordviks budget på 120 USD per månad samtidigt som all data lagras i Sverige.

## Centrala AWS tjänster inom Compute, Network och Storage

### Compute
**EC2** används för att köra WordPress servern. EC2 tillhandahåller virtuella servrar där operativsystem, Apache, PHP och WordPress installeras och konfigureras. I min lösning använder jag instantypen t3.micro för att kunna hålla budgeten.
#### EC2 ![ec2](bilder/ec2.png)

**Auto scaling group (ASG)** används för att automatiskt hantera antalet webbservrar. Om belastningen ökar kan fler EC2 instanser startas, om en EC2 instans slutar fungera markeras den som Unhealthy och den ersätts automatiskt. I denna miljö konfigurerade jag ASGn att skala upp när genomsnittliga CPU användningen överstiger 40%, för att ge god tid för ny EC2 instans att starta upp och bli redo. Jag konfigurerade Auto scaling att alltid ha minst 2 EC2 instanser aktiva och max 6. Desired capacity är på 2, det är hur många EC2 instanser som önskas vara aktiva samtidigt. När den skalar upp till 6 EC2 instanser kommer den klara trycket när 120 samtidiga besökare använder WordPress, även när en hel Availability Zone eller server faller bort. Detta bidrar till både skalbarhet och hög tillgänglighet.     
#### ASG ![asg](bilder/asg.png)

**Launch Template** innehåller konfigurationen för hur nya EC2 instanser ska skapas. Genom UserData installeras och konfigureras WordPress automatiskt. Det gör att nya servrar kan startas med samma konfiguration, utan manuell installation.      

**Applikation Load Balancer (ALB)** används som ingångspunkt för inkommande trafik från internet. I denna miljö är den konfigurerad som internet facing och är placerad i publika subnät. När en besökare ansluter sig till webbsidan tar ALB emot förfrågan och vidarebefordrar den till en Healthy EC2 instans via Target Group. ALB fördelar trafiken mellan tillgängliga EC2 instanser för att undvika att en enskild får för hög belastning.
#### ALB ![alb](bilder/alb.png)

**Target Group** används tillsammans med ALB och ansvarar för hälsokontroller på EC2 instanserna. Om en EC2 instans inte klarar hälsokontrollen markeras den som Unhealthy, ALB slutar skicka trafik till den och signal skicaks till ASG som terminerar EC2 instansen.     
#### Target Group health checks ![targetgroup](bilder/targetgroup.png)

### Network
**Virtual Private Cloud (VPC)** används för att skapa ett eget virtuellt nätverk för Nordviks infrastruktur. I lösningen använder jag adressutrymmet 10.0.0.0/16. I VPC kan jag styra IP-adresser, subnät, routing och nätverkssäkerhet. Public Subnet A och B ansluten till nordvik-public-rt som i tur är ansluten till nordvik-igw som är Internet Gateway. Privata databas subnäten ej anslutna till internet.
#### VPC ![vpc](bilder/vpc.png)

Subnets delar upp VPC nätverket i mindre delar. Jag har fördelat nätverket över två Availability Zones för att öka tillgängligheten. Jag använder publika subnät för ALB och EC2. Privat subnät för databasen RDS samt stängt av publib åtkomst till den. Detta separerar resurserna och begränsar åtkomsten till databasen. De publika subnäten har routing mot internet via en Internet Gateway, vilket gör det möjligt för besökare att nå webbportalen via ALB.
#### Subnets ![subnets](bilder/subnets.png)

**Internet Gateway** kopplas till VPC och gör det möjligt för resurserna i de publika subnäten att kommunicera med internet. Den används bland annat för att besökare ska kunna nå WordPress portalen via ALB.
    
**Route Tables** styr hur nätverkstrafik skickas mellan olika nätverk. I lösningen används en route table för de publika subnäten där trafik till internet skickas via Internet Gateway. På så sätt kan resurser i de publika subnäten nå internet medan databasen hålls i privata subnät utan direkt internetåtkomst.
#### Publika subnäten kopplade till public-rt, privata subnäten ej kopplade ![rt](bilder/routetables.png)

**Security Groups** fungerar som virtuella brandväggar och styr vilken trafik som tillåts till och från AWS resurser. Jag använder separata säkerhetsgrupper för olika delar av infrastrukturen. Exempelvis tillåter webbservrarnas säkerhetsgrupp trafik från ALB säkerhetsgrupp, medan databasens säkerhetsgrupp endast tillåter MySQL trafik på port 3306 trafik från webbservrarnas säkerhetsgrupp. EFS säkerhetsgrupp tillåter NFS trafik på port 2049 från webbservrarna säkerhetsgrupp. Security Groups är stateful vilket betyder att trafik som tillåts in, tillåts ut automatiskt.
#### Säkerhetsgruppen för databasen tar endast emot trafik från webbservrarnas säkerhetsgrupp på port 3306 ![secgroups](bilder/securitygroups.png)

**Network ACLs (NACL)** ger ytterligare ett lager av nätverkssäkerhet genom att kontrollera inkommande och utgående trafik på subnätsnivå. Till skillnad från Security Groups är NACLs stateless, vilket innebär att både inkommande och utgående trafik måste tillåtas separat. NACLs används som ett extra lager skydd i nätverket enligt Defence in Depth. I Nordviks miljö har jag skapat ett Public NACL som kopplas to PublicSubnetA och PublicSubnetB samt ett Private NACL som är kopplat till PrivateDbSubnetA och PrivateDbSubnetB. På så sätt kontrolleras trafiken separat för de publika och privata subnäten.
#### Inbound rules till Public-Nacl ![naclin](bilder/naclin.png)
#### Outbound rules till Public-Nacl ![naclout](bilder/naclout.png)
#### Inbound rules till Private-Nacl ![pnaclin](bilder/pnaclin.png)
#### Outbound rules till Private-Nacl ![pnaclout](bilder/pnaclout.png)


**Administrativ åtkomst** sattes upp för SSH in till EC2 instanser, inloggning in till WordPress Admin panel eller browsa /var/www/html/wp-admin i WordPress. Adressen är satt på Nordviks kontorsnät 198.51.100.0/24.
#### HTTP från ALB säkerhetsgrupp tillåts samt SSH från Nordviks kontorsnät till EC2 instanserna ![ssh](bilder/ssh.png)

### Storage
**Relational Database Service (RDS)** används för att hantera WordPress databasen med MySQL. RDS är en hanterad databastjänst där AWS sköter delar av administrationen, exempelvis underhåll, databashantering, lagring, skalning och failover. Jag valde instanstypen db.t3.micro för Nordviks miljö för att hålla mig inom budgeten. Enligt Nordviks uppskattningar växer databasen med cirka 100 MB per månad vilket blir ungefär 1.2 GB om året. Jag konfigurerade databasen med 20 GB initial lagring och aktiverade Storage autoscaling upp till 50 GB. Detta gör att lagringsutrymmet kan öka vid behov och minskar tiden som behöver läggas på drift. Databasen ligger i privata subnät och är inte direkt nåbar från internet. Jag har aktiverat Multi-AZ för att öka tillgängligheten genom att ha en standby databas i en annan Availability Zone. Om den primära databasen slutar fungera kan AWS automatiskt genomföra en failover till standby databasen. Webbservrarna ansluter till databsen via dess endpoint.
#### RDS ![rds](bilder/rds.png)

**Elastic File System (EFS)** används för delad fillagring mellan webbservrarna. Alla EC2 instanser monterar samma filsystem och kommer åt samma filer. Detta är viktigt eftersom webbservrarna ingår i en ASG och kan ersättas eller skalas ut automatiskt. Uppladdade bilder och dokument finns kvar även när en enskild EC2 instans avslutas eftersom filerna lagras separat från webbservrarna.

**EFS Mount Targets** används för att göra EFS filsystemet tillgängligt via nätverket i VPC. Jag har skapat mount targets i två olika Availability Zones så att webbservrarna kan ansluta till delade filsystemet. Detta bidrar till hög tillgänglighet och gör det möjligt för EC2-instanserna att komma åt samma filer.

**EFS Access Point** används för att styra hur webbservrarna får åtkomst till EFS-filsystemet. Den definierar en specifik katalog och användaridentitet som används vid åtkomst. Detta ger en mer kontrollerad åtkomst till den delade lagringen.
#### EFS Mounts ![efs](bilder/efs.png)

**Simple Storage Service** (S3) används för att lagra backups av RDS databasen och filerna från EFS. Ett automatiserat backupskript körs dagligen på webbservrarna. Det skapar en komprimerad databasbackup från RDS och en filbackup av WordPress från EFS. Dessa laddas sedan upp till separata kataloger i S3 bucketen, /database och /files. Bucketens livscykelregler gör att backups sparas i 30 dagar innan de tas bort automatiskt. S3 har även versionshantering aktiverad och server side encryption för att skydda lagrade objekt.
#### Automatisk backup togs, database/ och files/ skapades av backuscript i EC2 ![s3bucket](bilder/bucket.png)

### Backups
**Backups** körs automatiskt varje natt kl 02:15 UTC. Backupskriptet skapas via EC2 instansens Launch Template och installeras när varje EC2 instans startas. Eftersom flera EC2 instanser kan vara aktiva samtidigt använder skriptet en gemensam låsfil på EFS för att förhindra att flera instanser kör samma backup samtidigt. EC2 instansen som låser upp först kör resten av scriptet och backup skickas till S3 bucketen, övriga EC2 instanser avslutar scriptet.
```
cat > /usr/local/bin/nordvik-backup.sh <<BACKUP
#!/bin/bash
set -euo pipefail
exec 9>/var/www/html/wp-content/uploads/.nordvik-backup.lock
flock -n 9 || exit 0
timestamp=\$(date -u +%Y%m%d-%H%M%S)
secret=\$(aws secretsmanager get-secret-value --secret-id '${WordpressDbSecret}' --region '${AWS::Region}' --query SecretString --output text)
dbuser=\$(echo "\$secret" | jq -r .username)
dbpass=\$(echo "\$secret" | jq -r .password)
mysqldump --no-tablespaces --single-transaction -h '${Database.Endpoint.Address}' -u "\$dbuser" --password="\$dbpass" '${DbName}' | gzip > /tmp/nordvik-db-\$timestamp.sql.gz
aws s3 cp /tmp/nordvik-db-\$timestamp.sql.gz 's3://${BackupBucket}/database/' --sse AES256
tar -czf /tmp/nordvik-files-\$timestamp.tar.gz -C /var/www/html/wp-content uploads
aws s3 cp /tmp/nordvik-files-\$timestamp.tar.gz 's3://${BackupBucket}/files/' --sse AES256
rm -f /tmp/nordvik-db-\$timestamp.sql.gz /tmp/nordvik-files-\$timestamp.tar.gz
BACKUP
chmod 750 /usr/local/bin/nordvik-backup.sh
echo '15 2 * * * root /usr/local/bin/nordvik-backup.sh >> /var/log/nordvik-backup.log 2>&1' > /etc/cron.d/nordvik-backup
chmod 644 /etc/cron.d/nordvik-backup
systemctl enable --now crond
```

### IAM och åtkomst
**Identity and Access Management (IAM)** används för att styra vilka användare och tjänster som får åtkomst till AWS resurser. Målet är att följa principen om least privilege, vilket innebär att varje användare och resurs endast får de behörigheter som behövs för sin uppgift. Genom att använda IAM roller kan exempelvis EC2 instanser få åtkomst till andra AWS tjänster utan att behöva lagra åtkomstnycklar direkt på servrarna.

För Nordviks IT-drift används en IAM grupp med administrativa behörigheter. För admin åtkomst krävs det att inloggning sker via Nordviks kontorsnät, annars har man ej tillgång till resurser. Den externa konsulten tilldelas en separat IAM grupp med läsbehörighet. Det gör att konsulten kan läsa EC2 instanser, larm och loggar utan att kunna ändra resurser.
#### nordvik-it-admin som har administratörs rättigheter. Begränas åtkomst till Nordviks kontorsnät ![iamadmin](bilder/iamadmin.png)
#### Administratörskonto med i nordvik-it-admin ej inloggad via Nordviks kontorsnät. Har ej åtkomst till resurser ![adminrestrict1](bilder/adminrestrict1.png) 
![adminsrestrict2](bilder/adminrestrict2.png)
#### Administratörskonto med i nordvik-it-admin inloggad via Nordviks kontorsnät, har åtkomst till resurser som den ska ![adminrestrict3](bilder/adminrestrict3.png)
#### Externa konsulten som endast har läsrättigheter till EC2 instanser och CloudWatch Logs CloudWatch Dashboard ![iamconsult](bilder/iamconsult.png)
#### Externa konsulten kan ej stänga av EC2 då den bara har läsrättigheter ![consultrestrict](bilder/consultrestrict.png)

IAM roller för webbservrarna används för att styra kommunikationen och åtkomsten mellan AWS resurser. Webbservrarna tilldelas den anpassade IAM rollen nordvik-web-role genom en Instance Profile som konfigureras i Launch Template. Rollen ger EC2 instanserna de behörigheter som behövs för att hämta lösenord från Secrets Manager, läsa och ladda upp backups till S3, komma åt EFS och skicka övervakningsdata till CloudWatch. S3behörigheterna är begränsade så att EC2 instanserna kan ladda upp och vid behov läsa backups, men inte radera objekt. Detta minskar risken att backups raderas vid obehörig åtkomst till en webbserver.      

`CloudWatchAgentServerPolicy` för att skriva info EC2 om minne och disk till CloudWatch samt loggar till CloudWatch Logs.    

`NordvikAppSecretRead` för åtkomst till Secrets Manager.    

`NordvikBackupBucketNoDelete` Skriva och läsa backups till S3 bucket men ej radera.     

`NordvikEfsClientAccess` Mounta till EFS samt läsa och skriva filer. Detta gör att webbservrarna kan komma åt samma delade lagring. 
#### Behörigheter för EC2 instanserna ![iamweb](bilder/iamweb.png)

**Secrets Manager** används för att lagra känsliga uppgifter, exempelvis databaslösenord och WordPress admin inloggningsuppgifter. EC2 instanserna får genom sin IAM roll behörighet att hämta de specifika hemligheter som behövs. På så sätt behöver lösenorden inte lagras direkt i klartext direkt i CloudFormation templaten eller hårdkodas i server konfigurationen.     
`wordpress/database` användarnamn och lösenord för MySQL användaren wpuser. Denna användare har begränsade rättigheter jämfört med RDS master kontot och används av WordPress för att kommunicera med databasen.     
`wordpress/auth` används för att generera auth nycklar och salts. Detta är viktigt eftersom användarna annars kan bli utloggade när ALB skickar deras förfrågan till en annan EC2 instans.      
`wordpress/admin` användarnamn och lösenord för WordPress administratörskontot nordvikadmin. Denna används för att logga in och administrera WordPress sidan.       
`wordpress/rds/master` innehåller användarnamn och lösenord för RDS databasens master konto. EC2 instanserna använder dessa vid installation för att ansluta RDS, skapa den separata WordPress användaren `wpuser` och ge den behörighet till WordPress databasen.Master kontot har betydligt högre behörigheter och används inte av WordPress vid normal drift.
#### Alla secrets ![secrets](bilder/secrets.png)

## Central övervakning och loggning
CloudWatch används för att samla in och övervaka information från Nordviks webbservrar. Genom att samla övervakningen centralt kan jag följa systemets status från en och samma plats, även när infrastrukturen består av flera EC2 instanser i olika Availability Zones.

CPU användningen övervakas för att upptäcka när webbservrarna börjar få hög belastning. Om CPU användningen överstiger 70% under fem minuter skickas ett larm till Nordviks driftmejl. Detta är viktigt eftersom hög CPU användning kan innebära att servrarna får svårt att hantera inkommande trafik. I en miljö som ska vara skalbar och robust är det därför viktigt att upptäcka hög belastning i tid.

Minnesanvändningen övervakas för att upptäcka om EC2 instanserna börjar få slut på tillgängligt arbetsminne. Om minnesanvändningen överstiger 80% skickas ett larm till Nordviks driftmejl. Hög minnesanvändning kan påverka EC2 instansernas prestanda och i värsta fall leda till att tjänster slutar fungera som de ska.

Diskanvändningen övervakas för att upptäcka om lagringsutrymmet på EC2 instanserna börjar ta slut. Om diskanvändningen överstiger 80% skickas ett larm till Nordviks driftmejl. Detta är viktigt eftersom loggfiler, temporära filer och annan data kan fylla upp diskutrymmet och orsaka problem för webbservern.  

**Mailet som larmen ska till måste godkänna AWS prenumerationen innan den kan få larmen utskickade.** 

#### Test på alla uppsatta larm som skickar notis via mejl ![larm](bilder/larm.png)

Loggning används för att kunna undersöka vad som händer i systemet och underlätta felsökning. CloudWatch Agent skickar bland annat Apache loggar och loggar från uppstart av EC2 instanserna till CloudWatch Logs. Loggarna gör det möjligt att undersöka exempelvis felaktiga HTTP förfrågningar, problem vid uppstart och andra händelser på webbservrarna.

CloudWatch Dashboard samlar viktigt övervakningsinformation på en och samma plats. Där kan jag följa CPU användning, minnesanvändning, diskanvändning, trafik till webbportalen via ALB samt hälsostatus för webbservrarna. Dashboarden visar även de konfigurerade larmen och deras aktuella status.

Central övervakning är särskilt viktig i en skalbar moln miljö eftersom antalet webbservrar kan förändras automatiskt. När exempelvis Auto Scaling terminerar en EC2 instans kan driftpersonalen undersöka händelsen genom Auto Scaling History och använda CloudWatch mätvärden och loggar för att hitta eventuella bakomliggande problem. Genom dessa verktyg får driftpersonalen en bättre överblick över infrastrukturen, kan upptäcka kapacitetsproblem i tid och snabbare felsöka driftstörningar. Detta bidrar till bättre tillgänglighet, stabilitet och prestanda för Nordviks webbportal.
#### Dashboarden under ett CPU lasttest. Lasttestet motsvarande cirka 130 aktiva besökare på webbportalen. När belastningen ökar skalar ASG automatiskt antalet EC2 instanser från 2 till maximalt 6. Detta visar hur infrastrukturen anpassar sin kapacitet efter belastningen för att bibehålla webbportalens tillgänglighet och samtidigt undvika onödiga resurser när trafiken är låg ![dashboard](bilder/dashboard.png)

## Virtualiseringsnivåer
Virtualiseringsnivåer är olika sätt att köra tjänster och applikationer i en IT-miljö utan att behöva köra allt direkt på fysisk hårdvara. De tre vanligaste nivåerna är virtuella maskiner (VM), containers och serverless. De skiljer sig åt i hur applikationer körs, hur resurser används och hur mycket av infrastrukturen som behöver hanteras av IT driften.

### VM
En virtuell maskin är en virtualiserad dator med ett eget operativsystem. Man ansvarar vanligtvis själv för operativsystems konfiguration, uppdatering, säkerhet och program. En VM ger stor kontroll över miljön men kräver också mer administration. EC2 instanserna i Nordviks miljö är VMs som kör Linux.

### Containers
En container paketerar applikationens kod och beroenden så att den kan köras i en isolerad miljö. Containrar är vanligtvis lättare att köra än virtuella maskiner, kräver mindre resurser och de är enkla att distribuera mellan olika miljöer eftersom applikationens beroenden och konfiguratoin följer med. I AWS kan man använda Elastic Container Sserivce (ECS) för att hantera och köra containrar.

### Serverless
Serverless innebär att du kan köra kod utan att själv behöva skapa eller administrera virtuella servrar. Molnleverantören sköter den underliggande infrastrukturen och hanterar resurserna åt dig. I AWS används exempelvis AWS Lambda för att sätta upp serverless. Lambda funktioner är händelsedrivna så de körs bara när en viss händelse inträffar, exempelvis när en fil laddas upp till en S3 bucket. Man betalar baserat på funktionens körninstid och antal anrop, i stället för att betala för en server som står igång hela tiden.

## Cloud native
En möjlig vidareutveckling av lösningen är att använda en händelsestyrd och serverless Lambda funktion för att verifiera backups. När backups laddas upp till S3 kan en händelse automatiskt trigga en Lambda funktion som kontrollerar att båda databas och filbackupen finns och uppfyller de förväntade storlekskraven. Om en av backupen saknas kan kontrollen göras igen när nästa fil har laddats upp. Resultatet av kontrollen kan sedan skickas via SNS till driftpersonalen. Detta minskar behovet av manuella kontroller och tar Nordviks IT infrastruktur ytterliggare ett steg mot en cloud native lösning genom automatiserade, händelsestyrda och serverless tjänster.

## Återskapa mijön
Stacken skapar upp det mesta. Budget, Key pair och användare behöver skapas manuellt.   

### Skapa budget
Billing and Cost Management > Budgets > Create budget   
Use a template (simplified)     
Monthly cost budget     
Budget name = nordvik-budget    
Budget amount ($)= 120      
Email recipients = drift@nordvik.se     
CREATE BUDGET      

Mail skickas automatiskt när kostnad när 85%, 100%, och när forecast spend når 100%.

### Skapa key pair
EC2 > Key pairs > Create key pair       
Name = nordvik-key      
Key pair type = RSA     
Private key file format = .pem      
CREATE KEY PAIR     
Spara den säkert. För att kunna SSH in till instant behöver man också vara ansluten i Nordviks kontorsnät 198.51.100.0/24

### Användare
Template skapar IAM grupperna nordvik-consultant-readonly och nordvik-it-admin. Användarna behöver skapas och flyttas in i korrekt IAM grupp när miljön sätts upp.      

**Antal IAM användare: 4**      
nordvik-it-admin: 3, skapas i IAM gruppen `nordvik-it-admin`        
nordvik-consultant: 1, skapas i IAM gruppen `nordvik-consultant-readonly`      

**Skapa användare:**   

IAM > IAM users > Create user   
User name: it-admin1 > Markera `Provide user access to the AWS Management Console` > Autogenerated password > Sign-in duration > Custom > 2 hours > Next > Add user to group > `nordvik-it-admin` > Next > Create user > Download .csv file, denna fil innehåller användarnamn och lösenord för kontot och skickas till IT personalen som ska använda kontot. Lösenordet ändras vid första inloggning.           
Gör om samma steg för it-admin2 och it-admin3       

IAM > IAM users > Create user
User name: nordvik-consultant > Markera `Provide user access to the AWS Management Console` > Autogenerated password > Sign-in duration > Custom > 2 hours > Next > Add user to group > `nordvik-consultant-readonly` > Next > Create user > Download .csv file, denna fil innehåller användarnamn och lösenord för konsult kontot och skickas till den externa konsulten. Lösenordet ändras vid första inlogging.

### Skapa Nordvik stack
Ladda ner `nordvik-yaml` från https://github.com/nima1233/aws-MOV25/blob/main/examination/nordvik.yaml      
Logga in i AWS console med administratör rättigheter    
Välj region Europe (Stockholm)      
Öppna CloudShell längst ner till vänster        
I CloudShell > Actions > Upload file > välj `nordvik-yaml` som du laddade ner > Open
```
aws cloudformation deploy --template-file nordvik.yaml --stack-name nordvik --region eu-north-1 --capabilities CAPABILITY_NAMED_IAM
```
Stacken skapas i Europe (Stockholm). Notifikation mejl är satt på `drift@nordvik.se`     
Nordvikskontorsnät satt på `198.51.100.0/24`    
Prefix för resurser är `nordvik-`

## Nordviks webbportal
![webbportal](bilder/webbportal.png)

## Kostnadskalkyl
6 aktiva EC2 instanser (högsta kostnad per månad), cirka **117 USD** per månad    
2 aktiva EC2 instanser (lägsta kostnad per månad), cirka **85 USD** per månad     
Finns utrymme för EFS som växer med ungefär 500 MB per månad    

### I Genomsnitt kostar Nordviks IT-miljö cirka **101 USD** per månad ![kalkyl1](bilder/kalkyl1.png)![kalkyl2](bilder/kalkyl2.png)