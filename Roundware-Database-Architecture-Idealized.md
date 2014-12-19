This is a workspace to design a *perfect*  Roundware Server database data schema. It might not ever be fully implemented, but we will see what happens.

This uses Django abstract and multi-table models: https://docs.djangoproject.com/en/dev/topics/db/models/#multi-table-inheritance

```python
FileData(Model):
    fid = AutoField(primary_key=True)
    uid = ForeignKey(User)
    mimetype
    filesize
    created
    changed
    lang # The file/image language, defaults to NULL for undefined langauge.
    class Meta:
        abstract = True

File(FileData):
    file = FileField

Image(FileData):
    file = ImageField

Category(Model):
    cid = AutoField(primary_key=True)
    name
    label_create # "Who are you?"
    label_view # "Select gender(s)"
    default = ForeignKey(Tag)
    select_type
    enabled
    weight

Tag(Model):
    tid = AutoField(primary_key=True)
    cid = ForeignKey(Category)
    name
    description
    enabled
    weight
    assets = ManyToMany(Asset)

Project(Model):
    # [...] etc
    categories = ManyToMany(Category)
    # [...] etc

Asset(Model):
    aid = AutoField(primary_key=True)
    uid = ForeignKey(User)
    pid = ForeignKey(Project)
    asset_type
    created
    changed
    title
    description
    published #Submitted? Enabled?
    # Location??? - Should all Assets have a stored location? I don't think so...
    tags = ManyToMany(Tag) # May need to be care about the reference loop.

AssetAudio(Asset):
    duration
    # An asset will generally have one file, but optionally allow many to support
    # multiple languages. At least one File is required.
    files = ManyToMany(File)

AssetRecording(AssetAudio):
    latitude
    longitude

AssetSpeaker(Asset):
    latitude
    longitude
    maxdistance
    mindistance
    maxvolume
    minvolume
    stream_uri # Stream or file is required.
    stream_uri_backup
    files = ManyToMany(File)
    # Maybe we have a table of Speaker start times, so the loops can be synced across devices?

AssetImage(Asset):
    height
    width
    files = ManyToMany(Image)

AssetVideo(Asset):
    files = ManyToMany(File)
    height
    width
    fps
    duration

AssetText(Asset):
    text
    html

# Needed?
AssetIcon(AssetImage):
    pass

``` 

Incomplete!!!