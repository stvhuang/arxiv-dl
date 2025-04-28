# arxiv-dl

Download papers from [arxiv.org](https://arxiv.org).

## Usage

```sh
./arxiv-dl [--src] <arxiv-url>
```

PDF is always downloaded.
Use `--src` to also download the source.

## Examples

```sh
# download PDF only
./arxiv-dl https://arxiv.org/abs/2011.13456

# download PDF and source
./arxiv-dl --src https://arxiv.org/abs/2011.13456
```

## Output

Files are saved under `arxiv/<id>_<title>/`:

```
arxiv/2011.13456_Score-Based_Generative_Modeling_through_Stochastic_Differential_Equations/
├── 2011.13456v2.pdf
├── arXiv-2011.13456v2.tar.gz
└── src/
    └── ...
```

## Dependencies

- `curl`
- `tar`
- `unzip`
