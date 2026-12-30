# activitypub-fuzz-data

This is a set of randomly-generated ActivityPub/Activity Streams objects, one object per file.

The point is to exercise the wide variety of types that Activity Streams object properties can have.

The dataset was generated using [activitypub-fuzz](https://github.com/social-web-foundation/activitypub-fuzz/) with these options:

```sh
activitypub-fuzz --count 10000 --directory <dir> --parent-type Object --seed 20261229
```

They should be helpful for testing activitypub parsing code.
