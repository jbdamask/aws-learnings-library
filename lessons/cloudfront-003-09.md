---
id: cloudfront-003-09
title: Never Grant the CloudFront OAC s3:ListBucket
services: [CloudFront, S3]
summary: With s3:ListBucket on the OAC, a request for "/" or any prefix becomes ListObjects and CloudFront serves the full bucket listing to anyone; grant only s3:GetObject and turn 403 misses into your own 404.
---

# Never Grant the CloudFront OAC s3:ListBucket

**Problem:** Opening the site's root URL (`https://example.com/`) returned raw XML instead of a page: `<ListBucketResult>` with the bucket name (which contained the account ID), every object key, size, ETag and timestamp. Every security review, cdk-nag and the unit tests had passed. The owner found it by visiting the site.

**Root Cause:** The bucket policy granted the CloudFront Origin Access Control both `s3:GetObject` and `s3:ListBucket`. ListBucket is commonly added on purpose so that a missing key returns `404 NoSuchKey` instead of `403 AccessDenied`. But with ListBucket, any request whose path maps to the bucket root or a "directory" (`/`, `/assets/`, `/?list-type=2`, `/?prefix=x`) is a `ListObjects` call that S3 now answers, and CloudFront relays it. The distribution had no `DefaultRootObject` for `/`, so the root URL listed everything.

Block Public Access (bucket-level or account-level) does **not** prevent this: the OAC is a trusted service principal with a `SourceArn` condition, not public access. A comment in the code even said "CloudFront never exposes a listing".

**Solution:** Grant the OAC `s3:GetObject` on objects only. Accept that a miss is `403` and map it yourself: an origin-group failover on 403/404 to a backend that returns a generic 404, or a custom error response. Scope the grant to the one distribution ARN, not `distribution/*`.

```ts
site.addToResourcePolicy(new PolicyStatement({
  principals: [new ServicePrincipal('cloudfront.amazonaws.com')],
  actions: ['s3:GetObject'],                       // never s3:ListBucket
  resources: [site.arnForObjects('*')],
  conditions: { StringEquals: { 'AWS:SourceArn': `arn:aws:cloudfront::${acct}:distribution/${distId}` } },
}));
```

Pin it so it can't come back:
- **Template test:** no `AWS::S3::BucketPolicy` statement with `Effect: Allow` may contain `s3:List*`, `s3:*` or `*`.
- **Post-deploy smoke check:** `curl` `/`, `/?list-type=2`, `/?versions`, `/?acl`, a prefix path and a missing key, and fail on `ListBucketResult`, `<Key>` or S3 `<Error>` bodies.

**Key Insight:** "Private bucket behind CloudFront" only means *CloudFront* can read it. Whatever you grant the OAC, you grant to every visitor.
