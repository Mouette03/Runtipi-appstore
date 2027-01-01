# Arcane Docker — Runtipi

## 🇬🇧 English

Arcane is a self-hosted web interface for managing Docker containers, images, networks, volumes, and Compose projects.

### ⚠️ Upgrading an existing Arcane v2 installation

**Do not install v3 over an older v2 database without first running Arcane 2.17.3.** This requirement applies to upgrades only, not to fresh installations.

1. **Start Arcane 2.17.3 at least once** with your existing data. If any job runs are marked **Needs attention**, resolve them before upgrading: v3 removes the **Resolve after review** action.
2. **Stop Arcane and make a backup.** Save `${APP_DATA_DIR}/data`, your Compose file, and your Runtipi configuration, including the existing `ENCRYPTION_KEY`. Also back up your Compose projects and their `.env` files if they live outside the data directory. Store the backup securely.
3. **Update the same Runtipi app.** The v3 image is `ghcr.io/getarcaneapp/manager:v3`. Keep the existing data mount and encryption key. The new Compose passes the existing Runtipi `ENCRYPTION_KEY` value to Arcane as `ARCANE_ENCRYPTION_KEY`. Do not generate a new key for an upgrade.
4. **Check the configuration changes.** `APP_URL` becomes `ARCANE_APP_URL`, `JWT_SECRET` is removed, and `ANALYTICS_DISABLED=true` becomes `ARCANE_ANALYTICS_ENABLED=false`. `DOCKER_HOST` is unchanged. If you have custom environment overrides, check them for old Arcane variable names before restarting.
5. **Verify the upgrade.** Open Arcane through your usual Runtipi URL, check that your projects and settings are still there, and open a container’s logs to verify the Docker socket proxy connection.

If you use remote agents or `arcane-cli`, upgrade them to v3 as well. Former direct agents must be re-enrolled. If your scripts supply cron expressions with a seconds field, adjust them to the new five-field format.

**Rollback:** Do not start v2 against a database already migrated by v3. Stop Arcane, restore the pre-upgrade backup and configuration, then restart with the old image.

### Fresh installation and first sign-in

For a fresh installation only, generate an encryption key and enter it in Runtipi as `ENCRYPTION_KEY`:

```bash
docker run --rm ghcr.io/getarcaneapp/manager:v3 /app/arcane generate secret
```

- **Username:** `arcane`
- **Initial password:** generated on first startup and written to `/app/data/initial-admin-password` inside the container. With this app’s data mount, the file is `${APP_DATA_DIR}/data/initial-admin-password` on the host.

Sign in with the generated password and change it when prompted. Do not use `arcane-admin` or generate a separate JWT secret for v3.

### 🐛 Bug reports

Please report issues specific to running Arcane with Runtipi, especially custom-domain access and reverse proxy behavior. Include your Arcane version and relevant logs, but remove passwords, tokens, and encryption keys before sharing.

## 🇫🇷 Français

Arcane est une interface web auto-hébergée pour gérer les conteneurs, images, réseaux, volumes et projets Docker Compose.

### ⚠️ Mise à jour d’une installation Arcane v2 existante

**Ne démarrez pas Arcane v3 sur une ancienne base v2 sans avoir d’abord lancé Arcane 2.17.3.** Cette étape concerne uniquement les mises à jour, pas les nouvelles installations.

1. **Démarrez Arcane 2.17.3 au moins une fois** avec vos données existantes. Si des exécutions de tâches sont marquées **Needs attention**, traitez-les avant la migration : la v3 supprime l’action **Resolve after review**.
2. **Arrêtez Arcane et faites une sauvegarde.** Sauvegardez `${APP_DATA_DIR}/data`, votre fichier Compose et votre configuration Runtipi, y compris la valeur actuelle de `ENCRYPTION_KEY`. Si vos projets Compose et leurs fichiers `.env` sont stockés ailleurs, sauvegardez-les aussi. Conservez la sauvegarde dans un emplacement protégé.
3. **Mettez à jour la même application Runtipi.** L’image v3 est `ghcr.io/getarcaneapp/manager:v3`. Gardez le montage de données et la clé de chiffrement existants. Le nouveau Compose transmet la valeur Runtipi `ENCRYPTION_KEY` à Arcane sous le nom `ARCANE_ENCRYPTION_KEY`. Ne générez pas de nouvelle clé pour une mise à jour.
4. **Vérifiez les changements de configuration.** `APP_URL` devient `ARCANE_APP_URL`, `JWT_SECRET` est supprimée et `ANALYTICS_DISABLED=true` devient `ARCANE_ANALYTICS_ENABLED=false`. `DOCKER_HOST` ne change pas. Si vous avez ajouté des variables personnalisées, vérifiez qu’elles n’utilisent pas d’anciens noms Arcane avant de redémarrer.
5. **Vérifiez que la migration s’est bien passée.** Ouvrez Arcane via votre adresse Runtipi habituelle, vérifiez que vos projets et paramètres sont toujours présents, puis ouvrez les logs d’un conteneur pour tester la connexion au proxy Docker.

Si vous utilisez des agents distants ou `arcane-cli`, passez-les aussi en v3. Les anciens agents directs doivent être réenrôlés. Si vos scripts fournissent des expressions cron avec un champ pour les secondes, adaptez-les au nouveau format à cinq champs.

**Retour arrière :** ne relancez pas la v2 sur une base déjà migrée par la v3. Arrêtez Arcane, restaurez la sauvegarde et la configuration d’avant migration, puis redémarrez avec l’ancienne image.

### Nouvelle installation et première connexion

Pour une nouvelle installation uniquement, générez une clé de chiffrement et renseignez-la dans Runtipi sous le nom `ENCRYPTION_KEY` :

```bash
docker run --rm ghcr.io/getarcaneapp/manager:v3 /app/arcane generate secret
```

- **Nom d’utilisateur :** `arcane`
- **Mot de passe initial :** généré au premier démarrage et enregistré dans `/app/data/initial-admin-password` dans le conteneur. Avec le montage de cette application, le fichier se trouve dans `${APP_DATA_DIR}/data/initial-admin-password` sur l’hôte.

Connectez-vous avec le mot de passe généré, puis changez-le lorsque l’interface vous le demande. N’utilisez pas `arcane-admin` et ne générez pas de secret JWT séparé pour la v3.

### 🐛 Rapports de bugs

N’hésitez pas à signaler les problèmes propres à l’utilisation d’Arcane avec Runtipi, notamment l’accès via un nom de domaine et le comportement du reverse proxy. Indiquez la version d’Arcane et joignez les logs utiles, sans inclure de mots de passe, de jetons ni de clés de chiffrement.