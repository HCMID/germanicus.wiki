# Spring, 2020, work plan


## Integrating work from 2019-2020 hackathons


- [Tasks for Friday MID sessions](https://github.com/HCMID/germanicus/wiki/Tasks)
- [Editorial policies](https://github.com/HCMID/germanicus/wiki/Policies)

### Already integrated

- Validation uses MID libraries current as of spring, 2020
- All DSE observations from 2019 and 2020 hackathons are now in the `dse` directory
- All paleographic observations from 2019 are in the `paleography` directory. (We did not record paleographic observations in the 2020 hackathon.)

### Not yet integrated

XML editions of the *Aratea* and of the scholia are organized by team in subdirectories of the `2019` and `2020` directories.  We need to integrate these into two XML files:

- `editions/aratea-bern88.xml` is the edition of the *Aratea*
- `editions/scholia-bern88.xml` is the edition of the scholia


## Challenges

We take our canonical references for the lines of the *Aratea* from the edition of Breysig. (You can find a CEX format version of Breysig in the file `aratea-breysig-1899.cex`.)  The sections of the Bern MS are often in a different order from Breysig, so we have to be sure when we add edited text from one of the hackathons that we put it in the correct place in the MS edition: we can't blindly follow Breysig's sequence.

