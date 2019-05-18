Now that the packaging recipe is merged I would like to ask if you are willing to take over the maintenance of the snap?  Here are the procedures:

1. [Creating your developer account](https://docs.snapcraft.io/creating-your-developer-account/6760) on the Snap Store.
2. [Post a snap name transfer request under the `store` topic category of the Snapcraft Forum](https://forum.snapcraft.io/search?q=transfer%20category%3Astore), you'll have to mention either your snap account id listed in <https://dashboard.snapcraft.io/dev/account/> or the associated e-mail address.  You may check out this example: [Transfer brook - store - snapcraft.io](https://forum.snapcraft.io/t/transfer-brook/4966)
  I can also make the post for you, in this case simply mention the aforementioned account details here.
3. After the name transfer is completed, you can start adding this repository to the [snapcraft build service](https://snapcraft.io/build) to set up the automatic snap build and publishing, you can manage the snap's release details at [the snap's releases page](https://snapcraft.io/_snap_identifier_/releases)

It's also fine if you don't want to take over, in this case I'll setup a repo on [Launchpad](https://launchpad.net) that will periodically sync this repository and build the snap.