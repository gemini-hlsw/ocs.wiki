For a basic setup of the OCS project follow the steps at [OcsDevelopmentSetup](#OcsDevelopmentSetup). First you need to configure `spdb` before setting up `OT`.

1. In `app/spdb/build.sbt` add your configuration profile. You may use the
   existing profiles as templates.
2. Compile the whole project.

   ```bash
   $ sbt compile
   ```
3. Switch `spd` project.

   ```bash
   $ sbt
   > project app_spd
   ```
4. Create a test database.

   ```bash
   > ocsDist Test
   ```
5. In another shell cd into `app/spdb/target/spdb/2016A-test.1.1.1/Test/<username> and run:

   ```bash
   $ ./spdb_2016A-test.1.1.1
   ```
6. Here you'll get a prompt where you can add your keys. Add them as a staff member.

   ```
   g! key set staff gemini <password>
   ```
7. Switch to sbt and build OT repeating the steps for `spdb`.

   ```
   > project app_ot
   > ocsDist Test
   ```
8. In another shell repeat steps 5. and 6. but for OT.
9. Start up OT and in the splash screen click on the `key manager` button and add a new key as staff.