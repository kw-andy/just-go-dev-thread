# just-go-dev-thread — the thread.just-go.dev site

The Jekyll site served at **https://thread.just-go.dev**: a daily (and weekly)
editorialized digest of newsletters. Custom light/dark "thread" theme.

Posts are written into `_posts/` by the digest job (see the
[newsletter-digest](https://github.com/kw-andy/newsletter-digest) repo), then the
site is built with the `jekyll/jekyll` Docker image and deployed to nginx.
