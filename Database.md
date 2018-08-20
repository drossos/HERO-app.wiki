Currently HERO data is being hosted on Google Firebase. The structure of the Firebase RealTime database is being used for storing patient metrics, as well as therapist sign-ins for the website.
<br><br>
# Structure of Database
<pre>
{
  "patients" : {
    "test_85" : {
      "email" : "testPatient@gmail.com",
      "id" : "test_85",
      "metric1" : 4,
      "metric2" : 0,
      "metric3" : 0,
      "name" : "test"
    }
  },
  "therapists" : {
    "admin_33" : {
      "email" : "testTherapist@gmail.com",
      "hash" : "02c044eead3d5e1c30240048bfe503526e113cc663e31177c97e5f936c8cc59a6b07921a738f88f14a363c24b231c6f3275e1d29b1a30ead3bf28f6cc6a78474",
      "id" : "admin_33",
      "name" : "admin",
      "salt" : "JVmDKoeCEeKc"
    }
  }
}<pre>
