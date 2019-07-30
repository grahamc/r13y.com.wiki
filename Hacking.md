Apply this patch to check.rs and report.rs:

```diff
--- a/src/bin/check.rs
+++ b/src/bin/check.rs
@@ -34,11 +34,9 @@ fn main() {
         nixpkgs_sha256sum: env::args().nth(2).unwrap(),
         result_url: "bogus".into(),
         subsets: vec![(
-            Subset::NixOSReleaseCombined,
+            Subset::Nixpkgs,
             Some(vec![vec![
-                "nixos".into(),
-                "iso_minimal".into(),
-                "x86_64-linux".into(),
+                "bash".into(),
             ]]),
         )]
         .into_iter()
```

to reduce the scope of the builds, and run:


```
$ cargo run --bin check -- 70503758fb4b37107953dfb03ad7c0cf36ad0435 15g8xckhzpp84p6gv526hb6c1r286qvn8i14w8msw6172jy3kj3c
``` 

it'll print info like:

```
1 / 94
2 / 94
3 / 94
```

which is the number of builds completed out of remaining.

Running with `RUST_LOG="info,cargo=warn"` will get more info:

```
$ RUST_LOG="info,cargo=warn"  cargo run --bin check -- 70503758fb4b37107953dfb03ad7c0cf36ad0435 15g8xckhzpp84p6gv526hb6c1r286qvn8i14w8msw6172jy3kj3c
[2019-07-30T19:16:56Z INFO  jobserver::imp] created a jobserver: Client { read: File { fd: 3, path: "pipe:[3324755]", read: true, write: false }, write: File { fd: 17, path: "pipe:[3324755]", read: false, write: true } }
    Finished dev [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/check 70503758fb4b37107953dfb03ad7c0cf36ad0435 15g8xckhzpp84p6gv526hb6c1r286qvn8i14w8msw6172jy3kj3c`
[2019-07-30T19:16:56Z INFO  check] Evaluating Nixpkgs [
    [
        "bash"
    ]
]
[2019-07-30T19:16:56Z INFO  check] stderr: Ok("trace: Importing: /nix/store/b92zkqk7pqaqa790yzmgskjvngqg8ai1-source/./default.nix")
[2019-07-30T19:16:56Z INFO  check] stderr: Ok("trace: Found «bash» in ./default.nix")
[2019-07-30T19:16:56Z INFO  check] Starting 3 threads
[2019-07-30T19:16:56Z INFO  check] Starting thread 1
[2019-07-30T19:16:56Z INFO  check] Starting thread 2
[2019-07-30T19:16:56Z INFO  check] Starting thread 3
[2019-07-30T19:16:56Z INFO  check] (thread-1) Checking: "/nix/store/ayxsf43db6gf7lx6pqdmm28b6zhj23gh-gmp-6.1.2.drv"
[2019-07-30T19:16:56Z INFO  check] (thread-2) Checking: "/nix/store/r4lwjq1nvwpaqabaaj5bv001xxfj4ziq-bash44-010.drv"
[2019-07-30T19:16:56Z INFO  check] (thread-3) Checking: "/nix/store/g0n3kkqjy5kkk8x5qnvmnir317qyw69k-expand-response-params.drv"
[2019-07-30T19:16:57Z INFO  check] (thread-3) Reproducible: "/nix/store/g0n3kkqjy5kkk8x5qnvmnir317qyw69k-expand-response-params.drv"
1 / 94
[2019-07-30T19:16:57Z INFO  check] (thread-3) Checking: "/nix/store/myfzvw3m2fzg7r3xkzr15c0flbc9mxiq-bash-4.4.tar.gz.drv"
[2019-07-30T19:16:57Z INFO  check] (thread-2) Reproducible: "/nix/store/r4lwjq1nvwpaqabaaj5bv001xxfj4ziq-bash44-010.drv"
2 / 94
[2019-07-30T19:16:57Z INFO  check] (thread-2) Checking: "/nix/store/kvg3g461qg0wv24rvx53cl2z58zi6wql-bootstrap-stage0-glibc.drv"
[2019-07-30T19:16:57Z INFO  check] (thread-2) Reproducible: "/nix/store/kvg3g461qg0wv24rvx53cl2z58zi6wql-bootstrap-stage0-glibc.drv"
3 / 94
[2019-07-30T19:16:57Z INFO  check] (thread-2) Checking: "/nix/store/s0cqz8kzr9cqzlkk6y5blah6cbp75ivq-binutils-2.31.1.drv"
```

If you patch the code to exit a bit early, it'll save a state file `reproducibility-log-COMMITID.json` which will have a list of builds to skip for next try.