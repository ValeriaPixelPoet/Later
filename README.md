# Later

**Personal journal · Diario personal**  
Android private preview · 0.2.0 · English and Spanish

Later opens to a blank page. Keep notes, memories, lists, ideas or dreams in one place. The Android app works offline and starts empty. It has no account, internet permission, advertising, analytics or synchronization service.

## Try it on a phone

1. Open the signed test APK on an Android phone. Check the name **Later**. The application targets Android 15 and sets Android 8 as the minimum. It requires an up-to-date Android System WebView. Device compatibility is still being tested.
2. Tap **Write your first entry**. The date is filled in. Titles and tags are optional. Back leaves a draft. Save the entry before making a backup.
3. Tap **ES** or **EN** to switch languages. Search by words, quoted phrases, dates, weekdays in either language or tags. Search ignores accents. Use **Date range** to narrow the list.
4. Choose **Add widget** on the empty journal or under **Files**. Confirm placement on your launcher. You can also hold an empty spot on the home screen and choose **Widgets → Later**. The widget opens the editor and resumes a pending draft. Journal text never appears on the widget.
5. Under **Files → Password settings**, you can set a passphrase of at least 12 characters. If enabled, Later locks when the activity stops. Changing or removing the passphrase requires your current one. There is no reset service.
6. Under **Files → Backup reminders**, choose weekly, every 30 days or every 90 days. Reminders start off. Allow notifications if you want them. Android may delay them. Saving a full JSON or encrypted backup resets the reminder clock. Sharing a file or exporting a subset does not.

## Move your journal to another phone

1. Save all drafts you want to keep. Only saved entries travel with a backup.
2. Select **Files → All entries → Encrypted backup**. Choose a separate backup passphrase. Store it somewhere you can access without the old phone.
3. Save the dated `.later` file. Copy it to your computer, external storage or the destination phone. You choose how it travels.
4. On the other phone, open Later and choose **Import backup**. Select the file and enter its backup passphrase. Set the journal password on that phone separately if desired.
5. Check your entry count and open several entries on the destination before erasing anything. Restoring merges by entry ID. The most recently edited copy wins. A previously deleted entry may come back if restored from an earlier backup.

Uninstalling or clearing the app's data can erase the only copy of the journal. Do a complete round trip with a sample entry first. Keep at least one tested backup outside the phone. A lost password cannot be recovered by the developer.

### Files and privacy

| File | Use | Protection |
| --- | --- | --- |
| .later | Move or restore saved entries and tags | Encrypted with the backup passphrase |
| .json | Restore or use with another tool | Readable plaintext |
| .pdf | Print or read a single entry, selected entries or all entries | Readable, image-based pages |
| .txt | Open and edit in any text editor | Readable plaintext |

The Android file picker and sharing menu put you in control of each transfer. A destination such as an email service or cloud folder can keep its own copy. Shared attachments have an app-private temporary copy, cleaned up at a later launch after 24 hours. Plain exports require confirmation. The app does not control a keyboard's data practices, physical access to an unlocked phone or copies made by recipients.

## En español

**Later** es un diario personal para Android. Funciona sin conexión, empieza en blanco y guarda las entradas en el teléfono. Puedes escribir sobre cualquier tema. Pulsa **ES** para cambiar el idioma.

- Elige **Escribe tu primera entrada**. Puedes dejar el título y las etiquetas en blanco. Al volver, se conserva el borrador. Guarda la entrada antes de hacer una copia.
- Busca palabras, fechas, días de la semana o etiquetas. El buscador reconoce palabras con o sin tildes.
- En **Archivos**, puedes añadir el widget, configurar una contraseña y activar recordatorios semanales o cada 30 o 90 días. El widget abre el diario sin mostrar lo que escribiste.
- Para cambiar de teléfono, guarda los borradores que desees conservar. En **Archivos**, selecciona **Todas las entradas** y **Copia cifrada**. Crea una contraseña para la copia y guárdala en un lugar seguro. Pasa el archivo `.later` al otro teléfono. Pulsa **Importar copia**, elige el archivo y escribe la contraseña de la copia. Verifica varias entradas antes de borrar nada.
- Los archivos PDF, de texto y JSON son legibles para quien los reciba. Solo las copias `.later` y JSON permiten recuperar las entradas. No hay servicio de recuperación de contraseñas. Desinstalar la aplicación o borrar sus datos puede eliminar tu diario.

Esta es una versión de prueba. Usa datos ficticios hasta confirmar que puedes recuperarlos.

## Developer notes

The installed application uses Java and a single bundled HTML, CSS and JavaScript interface in an Android WebView. All runtime assets ship inside the APK. No hosting, browser installation, Gradle service or third-party account is required to use Later.

- The journal lives in an AtomicFile under the app's no-backup directory. Android Keystore supplies an AES-256-GCM key in the default mode. In password mode the vault is encrypted with a key derived using PBKDF2-HMAC-SHA256, 600,000 rounds and a random 16-byte salt. Backups use a separate salt and passphrase. The file format retains the earlier journal-diario version 1 identifiers so the importer can read compatible earlier files.
- The WebView blocks network loads, navigation, content providers and general file access. Its bridge is limited to the offline journal. The activity requests screenshot protection and destroys the WebView when stopped.
- Reminders use JobScheduler. The manifest requests only notifications and boot completion for the optional persisted task. Reminder settings and the date of the last full backup are stored separately from journal text.
- The current preview holds the journal in memory and rewrites its encrypted file when saving drafts. This can slow down very long journals. It supports one new draft and one unfinished edit. Imports are capped at 50 MiB. Large PDFs can exhaust memory sooner. Export smaller date ranges when needed.
- The preview has no independent security audit. See [test results](TEST-RESULTS.md) for the checks actually performed.

### Build locally

The preview package is `org.later.journal.preview`. A production version should have a separate application ID and a signing key controlled by the publisher. Backup and restore is the migration path between these installations.

**Direct SDK build, Linux.** Install JDK 17 or 21, Android SDK Platform 35, Android Build Tools 35.0.0 and Python 3. Set `ANDROID_HOME` to the SDK root and run the following from the project directory.

```sh
bash scripts/build-sdk.sh
```

This produces `output/Later-0.2.0-test.apk` using AAPT2, javac, D8, zipalign and apksigner. It generates a local test key and password in `~/.later-private-test` on the first run. Keep these private and outside the project. Builds signed by another test key cannot update the supplied APK in place. The included source contains no signing keys.

**Android Studio or Gradle.** The Gradle project uses Android Gradle Plugin 8.7.3 and Gradle 8.9. The optional helper scripts download the checksum-verified Gradle distribution and build a debug variant. Run `bash scripts/build-private.sh` on macOS or Linux, or use `Build Later (Windows).cmd` on Windows after installing the Android SDK. These alternatives generate a differently signed debug build. The direct SDK route was used for this preview.

## Open source and distribution

This private source package uses the GNU General Public License version 3 only (GPL-3.0-only). See [LICENSE](LICENSE). No repository, website, signing service or release has been set up. See [RELEASE.md](RELEASE.md) for the optional GitHub distribution process.
