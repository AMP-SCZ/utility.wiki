
> for t in Open Psychs; do for c in Audio Video Transcript; do name=$t-$c-QC; echo $name; ./download_config.sh $name dpconfigs/$name.json; done; done