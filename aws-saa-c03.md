AWS SAA (Solution Architect Associate)

Il guide indica che l'esame ha 50 domande valutate più 15 non valutate, e il punteggio minimo per passare è 720 su 1000. I pesi sono: sicurezza 30%, resilienza 26%, alte prestazioni 24%, ottimizzazione dei costi 20%. Il guide descrive anche il candidato tipo come qualcuno con almeno un anno di esperienza pratica nella progettazione di soluzioni AWS, quindi i laboratori contano quanto la teoria.

Piano di studio (8 settimane, circa 8-10 ore/settimana)
Settimana	Focus	Domini / task
1	Fondamenta: Regioni, AZ, shared responsibility, IAM (utenti, gruppi, ruoli, policy), MFA, STS	D1 task 1.1
2	Sicurezza di rete e dei dati: VPC, security group, NACL, NAT, WAF, Shield, GuardDuty, Macie, Secrets Manager, KMS, ACM, VPN/Direct Connect	D1 task 1.2 e 1.3
3	Storage e database: S3 (classi, lifecycle), EBS, EFS, FSx; RDS, Aurora, DynamoDB, ElastiCache, read replica, RDS Proxy	D3 task 3.1 e 3.3, D2
4	Compute e architetture disaccoppiate: EC2 (famiglie, Auto Scaling), Lambda, Fargate, ECS/EKS, SQS, SNS, EventBridge, Step Functions, API Gateway	D2 task 2.1, D3 task 3.2
5	Alta disponibilità e DR: Route 53, ELB (ALB/NLB/GWLB), strategie DR (backup/restore, pilot light, warm standby, active-active), RPO/RTO, multi-AZ/multi-Region	D2 task 2.2
6	Rete avanzata e dati: CloudFront, Global Accelerator, Transit Gateway, PrivateLink, VPC endpoint; Kinesis, Glue, Athena, Lake Formation, DataSync, Storage Gateway	D3 task 3.4 e 3.5
7	Costi: Spot/Reserved/Savings Plans, Cost Explorer, Budgets, tag, tiering S3, NAT gateway, trasferimenti dati, Well-Architected Framework (tutti i pilastri)	D4
8	Simulazioni complete cronometrate, ripasso degli errori, servizi "confusi tra loro" (es. NLB vs ALB, SQS vs SNS vs EventBridge)	tutti

Un consiglio sul metodo: a fine di ogni settimana fai 20-30 domande sul tema e annota le risposte sbagliate. Le domande dell'esame sono quasi tutte scenari del tipo "qual è la soluzione più sicura/economica/resiliente", quindi allenarsi a eliminare i distrattori conta più che memorizzare.


Laboratori pratici (tutti fattibili sul Free Tier, con budget alert attivo)
Sicurezza (D1), il tuo punto forte da sviluppare
1. Metti in sicurezza l'account: MFA sul root, utente IAM admin, IAM Identity Center.
2. Scrivi una policy a minimo privilegio e testala con IAM Policy Simulator e Access Analyzer.
3. Accesso cross-account con ruolo e STS (serve un secondo account, anche gratuito).
4. Organizzazione multi-account con Organizations e una SCP che blocca una regione.
5. VPC con subnet pubbliche e private, NAT gateway, security group e NACL.
6. Cifratura: bucket S3 con chiave KMS gestita da te e key policy restrittiva; certificato con ACM su un ALB.
7. Secrets Manager con rotazione e una Lambda che legge il segreto.
8. Abilita CloudTrail, GuardDuty e Macie e osserva i finding.
Resilienza (D2)9. Applicazione web su ALB con Auto Scaling group su due AZ; "spegni" un'istanza e osserva il recupero.10. Coda SQS con Lambda consumer e DLQ; poi SNS con fan-out verso più code.11. API Gateway + Lambda + DynamoDB (architettura serverless completa).12. Failover con Route 53 (health check) e backup/restore di un RDS in un'altra Regione.
Alte prestazioni (D3)13. Sito statico su S3 con CloudFront e Origin Access Control.14. RDS con read replica e ElastiCache davanti, confrontando le latenze.15. VPC endpoint (gateway per S3, interface per un altro servizio) e VPC peering.16. Pipeline dati: Kinesis Firehose → S3 → Glue crawler → Athena (con conversione CSV → Parquet).17. Container su ECS con Fargate dietro un ALB.
Costi (D4)18. Regole di lifecycle S3 verso Glacier e tiering intelligente.19. Budget e alert, Cost Explorer, tag di allocazione costi.20. Calcola con il Pricing Calculator il costo di una stessa architettura con On-Demand, Savings Plans e Spot.
Attenzione ai costi: NAT gateway, ALB e RDS non sono gratuiti se lasciati accesi. Distruggi le risorse a fine laboratorio (meglio se definite con CloudFormation o Terraform, così riesci a cancellarle con un comando).

Dove trovare materiale gratuito
Ufficiale AWS
* Exam Guide SAA-C03 (docs.aws.amazon.com/aws-certification): la pagina che ho letto, con le sezioni "In-Scope" e "Out-of-Scope Services".
* AWS Skill Builder (skillbuilder.aws): corsi digitali gratuiti, Exam Prep e domande di esempio. Alcune funzioni (lab, simulazioni complete) sono in abbonamento.
* AWS Workshops (workshops.aws): laboratori guidati gratuiti, incluse le sezioni di sicurezza.
* AWS Well-Architected Framework e Well-Architected Labs (wellarchitectedlabs.com).
* Documentazione, whitepaper e Architecture Center su docs.aws.amazon.com e aws.amazon.com/architecture.
* AWS Free Tier (aws.amazon.com/free) e AWS Pricing Calculator.
* Serverless Land (serverlessland.com): pattern serverless pronti.
* GitHub aws-samples (github.com/aws-samples): esempi e template.
* Canale YouTube "AWS Events": sessioni di re:Invent su sicurezza, rete, DR e database.
Community
* freeCodeCamp su YouTube: corso completo gratuito per la SAA.
* Tutorials Dojo: cheat sheet gratuiti sui servizi (le simulazioni d'esame sono a pagamento, ma economiche).
* AWS re:Post (repost.aws): domande e risposte.
Sicurezza (per il tuo percorso)
* flaws.cloud e flaws2.cloud: sfide gratuite di sicurezza AWS.
* CloudGoat (GitHub, Rhino Security Labs): ambienti AWS volutamente vulnerabili da attaccare e analizzare. Usalo solo su un account di test dedicato.
Vuoi che trasformi il piano in un calendario con date precise a partire da quando pensi di iniziare, oppure che approfondisca uno dei laboratori di sicurezza con i passi dettagliati?
