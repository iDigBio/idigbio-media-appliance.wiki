Install anaconda

source ~/anaconda3/bin/activate root

conda install constructor

    cat > ~/.condarc <<EOF
    channels:
        - idigbio
        - defaults
    EOF

pip install -r dev-reqs.txt

./cut-release

constructor .