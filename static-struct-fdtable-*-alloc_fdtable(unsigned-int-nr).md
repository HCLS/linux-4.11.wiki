```c
 104 static struct fdtable * alloc_fdtable(unsigned int nr)
 105 {
 106         struct fdtable *fdt;
 107         void *data;
 108
 109         /*
 110          * Figure out how many fds we actually want to support in this fdtable.
 111          * Allocation steps are keyed to the size of the fdarray, since it
 112          * grows far faster than any of the other dynamic data. We try to fit
 113          * the fdarray into comfortable page-tuned chunks: starting at 1024B
 114          * and growing in powers of two from there on.
 115          */
 116         nr /= (1024 / sizeof(struct file *));
 117         nr = roundup_pow_of_two(nr + 1);
 118         nr *= (1024 / sizeof(struct file *));
 119         /*
 120          * Note that this can drive nr *below* what we had passed if sysctl_nr_open
 121          * had been set lower between the check in expand_files() and here.  Deal
 122          * with that in caller, it's cheaper that way.
 123          *
 124          * We make sure that nr remains a multiple of BITS_PER_LONG - otherwise
 125          * bitmaps handling below becomes unpleasant, to put it mildly...
 126          */
 127         if (unlikely(nr > sysctl_nr_open))
 128                 nr = ((sysctl_nr_open - 1) | (BITS_PER_LONG - 1)) + 1;
 129
 130         fdt = kmalloc(sizeof(struct fdtable), GFP_KERNEL_ACCOUNT);
 131         if (!fdt)
 132                 goto out;
 133         fdt->max_fds = nr;
 134         data = alloc_fdmem(nr * sizeof(struct file *));
 135         if (!data)
 136                 goto out_fdt;
 137         fdt->fd = data;
 138
 139         data = alloc_fdmem(max_t(size_t,
 140                                  2 * nr / BITS_PER_BYTE + BITBIT_SIZE(nr), L1_CACHE_BYTES));
 141         if (!data)
 142                 goto out_arr;
 143         fdt->open_fds = data;
 144         data += nr / BITS_PER_BYTE;
 145         fdt->close_on_exec = data;
 146         data += nr / BITS_PER_BYTE;
 147         fdt->full_fds_bits = data;
 148
 149         return fdt;
 150
 151 out_arr:
 152         kvfree(fdt->fd);
 153 out_fdt:
 154         kfree(fdt);
 155 out:
 156         return NULL;
 157 }
```


## Overview

## Analysis

#### Parameter
* unsigned int nr