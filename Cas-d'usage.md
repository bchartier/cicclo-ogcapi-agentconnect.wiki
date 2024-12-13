## Cas d'usage pour l'API Features - partie cliente

**CU-AFC-01 : Mise en ligne de données à l’aide de l’API Features**<br>
Un utilisateur qui publie des données sur la plateforme peut choisir de les rendre accessibles via l’API Features (de manière similaire à d’autres modes de diffusion des données, tel que WFS par exemple).

**CU-AFC-02 : Référencement de l’API Features dans les fiches de métadonnées de données**<br>
Un utilisateur qui publie des données sur la plateforme peut intégrer des liens vers les collections de services API Features afin que les utilisateurs du catalogue puissent facilement exploiter ces données (cf. cas d’usage CU-AFC-03 et CU-AFC-04 notamment).

**CU-AFC-03 : Chargement d’une collection d’un service API Features dans une visionneuse cartographique de la plateforme**<br>
Un utilisateur de la plateforme souhaite charger dans une visionneuse les données d’une collection d’un service API Features en fournissant l’URL du service et le nom de la collection.<br>
Si cette collection est en accès restreint et qu’il dispose des autorisations de consultation, il doit pouvoir charger les données en s’authentifiant sur la plateforme hébergeant le service API Features.
Le chargement des données du service API Feature doit être possible que le service soit hébergé sur la plateforme de la visionneuse ou sur une autre plateforme.<br>
Le chargement des données doit être possible si le système de coordonnées de la visionneuse est supporté par le service API Features. L’éventuelle incompatibilité des systèmes de coordonnées supportés par l’un et l’autre doit être signalée à l’utilisateur.

**CU-AFC-04 : Chargement d’une collection d’un service API Features dans une visionneuse cartographique de la plateforme à partir du catalogue de données**<br>
Un utilisateur de la plateforme souhaite charger dans une visionneuse les données d’une collection d’un service API Features depuis le catalogue de la plateforme.<br>
Ce cas d’usage est identique à CU-AFC-03 à l’exception du fait que l’utilisateur ne fournit pas l’URL et le nom de la collection à charger. Dans le catalogue de la plateforme, lorsqu’il consulte la fiche de métadonnées de cette collection, il clique sur un lien ou un bouton du catalogue qui lui propose de charger les données dans une visionneuse de la plateforme.

**CU-AFC-05 : Accès à l’interface OpenAPI d’un service API features**<br>
Un utilisateur de la plateforme souhaite explorer l’API Features de la plateforme. Le portail internet de la plateforme met à disposition un lien vers l’interface OpenAPI des services API Features qu’elle héberge (pas exemple via son catalogue ou une autre page spécialisée).<br>
Si l’utilisateur est authentifié, l’usage de l’interface OpenAPI lui permet également d’interroger les jeux de données en accès restreint sur lesquels il dispose d’autorisations.

## Cas d'usage pour ProConnect

**CU-AC-01 : Accès non authentifié**<br>
Un internaute souhaite consommer les services correspondants aux données librement accessible de la plateforme, notamment accéder aux services INSPIRE. Il peut accéder à ces données sans procéder à aucune authentification (AgentConnect ou autre).

**CU-AC-02 : Création d’un compte associé local à la plateforme**<br>
Un utilisateur disposant d’un compte AgentConnect doit pouvoir s’authentifier à l’aide de ce compte sur la plateforme. Si cet utilisateur ne possédait pas déjà un compte local à la plateforme, celle-ci lui crée automatiquement (à la première authentification sur la plateforme) un compte local associé afin que des autorisations spécifiques puissent lui être octroyées (autorisations qui ne peuvent pas être gérées au niveau des fournisseurs d’identités externes). Dès la première authentification avec AgentConnect le compte créé doit permettre à l’utilisateur de naviguer sur la plateforme et utiliser les services en mode authentifié (ce qui ne présuppose pas que des droits particuliers lui ait déjà été octroyés).

**CU-AC-03 : Authentification et données en accès restreint**<br>
La plateforme met à disposition des jeux de données en accès restreint et réservé à l’administration.<br>
Un agent de la fonction publique (par exemple un agent d’une mairie) souhaite accéder à cette donnée. S’il dispose d’un compte AgentConnect, il peut l’utiliser pour s’authentifier sur la plateforme et accéder aux données et services pour lesquels des autorisations lui ont été octroyées.<br>
Rappel : Les autorisations attribuées par les administrateurs de la plateforme aux différents groupes d’utilisateurs permettent à ces premiers de contrôler qui peut accéder aux données et aux services associés. L’intégration d’AgentConnect ne modifie pas ce principe.

**CU-AC-04 : Réconciliation automatique avec AgentConnect**<br>
Lorsqu’un agent disposant déjà d’un compte local à la plateforme s’authentifie pour la première fois avec AgentConnect une réconciliation d’identité doit être tentée par la plateforme. Si cette réconciliation réussit l’utilisateur doit en être informé explicitement. La réconciliation est finalisée par l’utilisateur lorsque la plateforme vérifie qu’il est bien le détenteur du compte local (par exemple par l’envoi d’une demande de validation à l’adresse mél renseignée sur son compte local à la plateforme ou en saisissant les paramètres d’identification propres à son compte local). Une fois cette réconciliation finalisée, l’utilisateur dispose des mêmes autorisations qu’il soit authentifié à l’aide de son compte local ou d’AgentConnect.

**CU-AC-05 : Réconciliation manuelle d’un compte local avec AgentConnect**<br>
Un utilisateur disposant d’un compte local sur la plateforme et d’une identité sur AgentConnect pour lesquels la réconciliation automatique ne fonctionne pas doit pouvoir indiquer à la plateforme qu’il dispose d’un compte AgentConnect pour que ces identités soient associées afin que les autorisations déjà octroyées via le compte local puissent s’appliquer lorsque l’agent s’authentifie via AgentConnect.<br>
Par exemple, une fois connecté avec son compte local à la plateforme, l’utilisateur dispose d’une fonction lui permettant de se connecter à AgentConnect. La plateforme enregistre alors de manière pérenne l’association entre le compte local et l’identité AgentConnect.

**CU-AC-06 : Attribution d’autorisation saprès authentification avec AgentConnect**<br>
Lorsqu’un compte local est créé à l’issue d’une authentification avec AgentConnect ou lorsqu’une réconciliation d’identité est effectuée par la plateforme (manuelle ou automatique) et si le compte local ne disposait pas encore d’autorisations spécifiques, alors la plateforme peut associer l’utilisateur à un groupe d’utilisateurs correspondant à son organisation d’appartenance (en exploitant son adresse mél professionnelle).