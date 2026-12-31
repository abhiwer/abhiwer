<h1 align="center">Hi, I'm Abhinav Priyadarshi 👋</h1>

<p align="center">
  <b>Data Engineer in the UK · I build systems software from scratch: a GPT-2 training stack, a database engine and a self-hosting compiler</b>
</p>

<p align="center">
  <a href="https://abhinavpriyadarshi2020.com"><img src="https://img.shields.io/badge/Website-abhinavpriyadarshi2020.com-1f3a5f?style=flat-square" alt="Website"></a>
  <a href="https://www.linkedin.com/in/abhinavpriyadarshi2020"><img src="https://img.shields.io/badge/LinkedIn-abhinavpriyadarshi2020-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://orcid.org/0009-0003-0252-9485"><img src="https://img.shields.io/badge/ORCID-0009--0003--0252--9485-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://huggingface.co/saraswatisystems"><img src="https://img.shields.io/badge/Hugging%20Face-saraswatisystems-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
</p>

## About me

- 🛠️ **Day job:** Data Engineer at BT Group since 2022. I build batch and streaming pipelines on Google Cloud (Apache Beam/Dataflow, Kafka, Airflow, BigQuery), handling up to 5 TB+ a day.
- 🔬 **Outside work:** I learn how systems work by building them. I wrote a GPT-2 training framework with hand-written CUDA kernels, a multi-model database engine in pure Python, and a compiler that compiles itself. All three are public under [Saraswati Systems](https://github.com/SaraswatiSystems).
- 🎓 Google Cloud Professional Data Engineer · CQF (Certificate in Quantitative Finance) · MSc Engineering, Nottingham Trent University.

## Featured projects

| Project | What it is | Links |
|---|---|---|
| **LLM Training Framework** | Trains GPT-2 from scratch on one NVIDIA GPU with hand-written CUDA kernels (flash attention, fused cross-entropy) and no PyTorch in the training path. Small, Medium and Large (720M parameters) models trained with it are on Hugging Face. | [Repository](https://github.com/SaraswatiSystems/llm-training) · [Docs](https://saraswatisystems.github.io/llm-training/) · [Models](https://huggingface.co/saraswatisystems) |
| **Universal Database** | Row, column, time-series, blob and vector storage in one engine, with SQL, a write-ahead log, MVCC and Raft replication. Pure Python 3.12+, no required dependencies. `pip install universal-database` | [Repository](https://github.com/SaraswatiSystems/universal-database) · [Docs](https://saraswatisystems.github.io/universal-database/) · [PyPI](https://pypi.org/project/universal-database/) |
| **MyLang** | An experimental systems language with Rust-like syntax. Its compiler is written in the language itself, rebuilds itself byte for byte and writes Linux x86-64 executables directly, with no assembler, linker or C library. Early preview. | [Repository](https://github.com/SaraswatiSystems/mylang) · [Docs](https://saraswatisystems.github.io/mylang/) |
| **Quantised Qwen2.5-Coder** | 1.5B and 7B Instruct models quantised to 4 bits with my own quantiser (standard AWQ format). | [1.5B](https://huggingface.co/saraswatisystems/Qwen2.5-Coder-1.5B-Instruct-AWQ-GPTQ) · [7B](https://huggingface.co/saraswatisystems/Qwen2.5-Coder-7B-Instruct-AWQ-GPTQ) |

## Research reports

Technical reports on this work, each with a DOI on Zenodo (CC BY 4.0, not peer reviewed):

- [A 30B Mixture-of-Experts Model in Half a Consumer GPU: Where the Bytes and the CPU Go](https://doi.org/10.5281/zenodo.25821558)
- [The Loss Was Right and the Gradients Were Wrong: Silent Errors in a Hand-Written FP16 Training Path for GPT-2](https://doi.org/10.5281/zenodo.25821919)
- [A Multi-Model Database Engine in Pure Python: System Description](https://doi.org/10.5281/zenodo.25822086)
- [MyLang: A Self-Hosting Compiler for a Rust Dialect That Writes x86-64 ELF Executables Directly](https://doi.org/10.5281/zenodo.25823259)
- [A "Within N Tasks" Pass-Count Gate Cannot Reliably Judge Quantised Code Models](https://doi.org/10.5281/zenodo.25823795)
- [What "Zero Bad Seeds" Did Not Show: A Seeded-Mutant Audit of a Power-Loss Simulator for a Copy-on-Write Page Store](https://doi.org/10.5281/zenodo.25829115)
- [Language Routing and a Log-Probability Cascade Did Not Match the Larger Model at Lower Cost for One Pair of 4-bit Code Models: A Negative Case Study](https://doi.org/10.5281/zenodo.25830570)

## Tech I work with

**Data engineering:** Python · SQL · Apache Beam / Dataflow · Kafka · Spark · Airflow · BigQuery · Pub/Sub · Terraform · Docker · GitLab CI/CD

**Systems and ML:** C · C++ · CUDA · GPU kernels · quantisation · database internals · compilers

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud">
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka">
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Spark">
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
</p>

## Get in touch

Open to Data Engineer, Data Platform and ML/AI engineering roles across the UK. The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/abhinavpriyadarshi2020).

![Profile views](https://komarev.com/ghpvc/?username=abhiwer&label=Profile%20views&color=1f3a5f&style=flat-square)
