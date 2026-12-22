# Two Lean proofs of W(3,15) = 218

Supplementary material for [Left to Solve PR #334287](https://github.com/lefttosolve2/open-math-agents/pull/334287). The submitted batch covers selected steps. This branch makes both full local formalizations reproducible on Lean and Mathlib 4.36.0. The platform runs its own checks on the files in the pull request.

[Download the source kit](Green14-rebuild.zip) | [Detailed proof guide](REBUILD.md) | [The two colorings at 217](complete/Guide217.md) | [Connection to the two endpoint claims](complete/Endpoints.md)

The [direct proof](complete/GreenFourteen.lean) rules out every coloring at 218. The [second proof](complete/ViaPrefix.lean) first classifies all avoiding colorings at 217. Exactly two survive, one the reverse of the other. The [lower bound and interval translation](complete/Connect218.lean) are shared. The computational searches are separate. See the Lean reports for [the direct proof](complete/GreenFourteen.report.txt), [the count](complete/Finite217.report.txt) and [the second proof](complete/ViaPrefix.report.txt).

## Reproduction

The ZIP contains source code, manifests, proof reports and credits. Its SHA-256 is `eaba1c3d5f18497aec0e34ac363c081b73c910a5cdf018df2bd646e465543709`. The copy here can also be browsed directly, with the kit's original README under [REBUILD.md](REBUILD.md). Review the code before use. The scripts compile native search code locally and generate the Lean modules. Lean checks the proof terms. No native search library is imported into the proof.

On Windows x64, use a CPU with POPCNT, Python 3.11 or later, an existing Lean and Mathlib 4.36.0 project, and the Clang and LLD tools from the Lean toolchain. Reserve several GB of disk space and allow many hours for a full Lean check. From the extracted kit directory, set the Mathlib project path and run the following PowerShell commands. Use a fresh output directory for each proof.

~~~powershell
$mathlib = Read-Host 'Path to your existing Mathlib 4.36.0 project'
$kit = (Get-Location).Path
$py = (Get-Command python.exe).Source
$tools = "$HOME/.elan/toolchains/leanprover--lean4---v4.36.0/bin"
$env:LEAN_NUM_THREADS = '1'
$env:PYTHONUTF8 = '1'
& $py "$kit/complete/lower.py"
if ($LASTEXITCODE) { throw 'Witness check failed' }
foreach ($n in 218,217) {
    $dest = Join-Path $kit "generated-$n"
    & $py "$kit/complete/regenerate.py" $n $dest --tool-dir $tools
    if ($LASTEXITCODE) { throw 'Source regeneration failed' }
    $check = if ($n -eq 218) { 'verify_sources.py' } else { 'verify217.py' }
    Push-Location -LiteralPath $mathlib -ErrorAction Stop
    try {
        & "$HOME/.elan/bin/lake.exe" env $py "$dest/sources/$check" --compile "$dest/build"
        if ($LASTEXITCODE) { throw 'Lean verification failed' }
    } finally {
        Pop-Location
    }
}
~~~

On 22 December 2026 the searches run from this kit regenerated all 976 direct-proof sources and 1,051 classification sources byte for byte against the locally checked files. The manifests record hashes for [218](complete/sources.tsv) and [217](complete/sources217.tsv). The proof reports list only `propext`, `Classical.choice` and `Quot.sound` for the two final equalities and the count.

The numerical result is known. See [Ahmed, Kullmann and Snevily, Table 1](https://arxiv.org/abs/1102.5433v4) and [Ahmed's 217-position example](https://math.colgate.edu/~integers/j6/j6.pdf#page=7). See the source headers, [license](upstream/LICENSE) and [notice](upstream/NOTICE) for credits and provenance.
