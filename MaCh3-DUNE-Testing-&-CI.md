# Testing in MaCh3 DUNE
## Actions overview
Currently the following actions are implemented/about to be implemented in DUNE
* CI Build tests
* Automatic containerisation upon PR acceptance to develop or tag production
* Event Rate comparison tests
* Linting
* Strict tag checking [feat/bug_fix/patch_bump/etc.]

# Code Checks
## Build Instructions
By default DUNE does not build the testing directory and requires the `-DMACH3_BUILD_TESTS=ON` command line instruction. This currently adds the following tests:
* `TestEventRates` : Compares event rates with pre-defined file in `test/test_results`

The stable files for test results should be stored in `test/test_results` and configurations should be saved in `test/test_configs`. Currently the tests can be configured in the following ways
* The comparison itself can be skipped via the `SkipChecks` option in the configuration
* The true result file can be set in TestResultsFile

An example of this might be
```
General:
  OutputFile: "DuneEventRates.root"
  DUNESamples: ["configs/Samples/SamplePDFDune_FHC_numuselec.yaml"] #, "configs/Samples/SamplePDFDune_RHC_nueselec.yaml"]	
  #Nu-FIT
  #OscillationParameters: [0.310, 0.582, 0.224, 7.39E-5, 2.5254E-3, -2.498]
  # T2K-like best-fit
  OscillationParameters: [0.307, 0.528, 0.0218, 7.53e-5, 2.509e-3, -1.601, 1284.9, 2.848]
  OscillatorConfigName: "configs/OscillatorObj.yaml"
  Systematics:
    XsecCovFile: ["configs/CovObjs/xsec_covariance_DUNE_systs_2022a_FD_v3_xsec.yaml"]
    XsecCovName: "xsec_cov"
    XsecStepScale: 0.1
    XsecAtGen: false 
    OscCovFile: ["configs/CovObjs/OscCov_PDG2021_v2.yaml"]
    OscCovName: "osc_cov"

  Tests:
    SkipChecks: False
    TestResultsFile: tests/test_results/EventRatesV2TDR.txt
```

## Usage notes
CVMFS may randomly break causing some file I/O issues

