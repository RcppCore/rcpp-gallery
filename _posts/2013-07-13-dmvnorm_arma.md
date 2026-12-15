---
title: Faster Multivariate Normal densities with RcppArmadillo and OpenMP
author: Nino Hardt (2013, 2026), Dicko Ahmadou (2013), Benjamin Christoffersen (2020)
license: GPL (>= 2)
tags: armadillo openmp featured
updated: Feb 2, 2020 and Dec 15, 2026
summary: Fast implementation of Multivariate Normal density using RcppArmadillo and OpenMP.
layout: post
src: 2013-07-13-dmvnorm_arma.Rmd
---

The Multivariate Normal density function is used frequently for a number of
problems. Especially for MCMC problems, fast evaluation is important.
Multivariate Normal likelihoods, priors, and mixtures of Multivariate Normals
require numerous evaluations, thus speed of computation is vital. We show
dramatic increases in speed by using efficient algorithms, RcppArmadillo,
memory-layout-aware C++, and OpenMP.

This post has evolved over more than a decade alongside R, `mvtnorm`, and
RcppArmadillo, from the original 2013 implementation, to Benjamin
Christoffersen's 2020 refinements, to a 2026 revisit focused on zero-copy Rcpp
interfaces and column-major cache locality. To reflect that evolution, each
function below is suffixed with the year its implementation first appeared in
this article, and all benchmarks report speedups relative to current
`mvtnorm::dmvnorm()` (`1.0x`).

### Pure R Baselines

The `dmvnorm()` function from the `mvtnorm` package is the standard R
implementation. When this article was first written in 2013, `mvtnorm::dmvnorm()`
used `mahalanobis()` and `eigen()`, and Peter Rossi (author of `bayesm`) called
our attention to `bayesm`'s much faster pure R Cholesky-based implementation
`dMvn()` (the matrix-equivalent version of `lndMvn`). Modern `mvtnorm::dmvnorm()`
has since adopted the same Cholesky + `backsolve()` approach internally, making
the two pure R baselines much closer today:


{% highlight r %}
dMvn <- function(X, mu, Sigma, log = FALSE) {
    k <- ncol(X)
    rooti <- backsolve(chol(Sigma), diag(k))
    quads <- colSums((crossprod(rooti, (t(X) - mu)))^2)
    res <- -(k / 2) * log(2 * pi) + sum(log(diag(rooti))) - 0.5 * quads
    if (log) res else exp(res)
}
{% endhighlight %}

### 2013 Implementations (Original RcppArmadillo + OpenMP)

Translating the vectorized Cholesky approach into RcppArmadillo, we precompute
the inverse of the upper-triangular Cholesky decomposition of the covariance
matrix ahead of the main loop over the rows of `X`. The loop can easily be
parallelized with OpenMP, and the code stays concise and R-like. For instance,
the inverse Cholesky decomposition can be moved inside the loop if varying
covariance matrices are needed. (Multiplying by a precomputed inverse Cholesky
factor is faster but slightly less numerically stable than a triangular
backsolve, as used in `Mahalanobis_2020` below.)

We also include the original 2013 translation of `mvtnorm::dmvnorm()`
(`dmvnorm_arma_2013`) and the original OpenMP version (`dmvnrm_arma_mc_2013`).
Note that the original 2013 post had an integer division `-(xdim/2)` in
`constants`, which was corrected to a floating-point division (in 2014 for the
single-core function, in 2020 for the OpenMP version) so odd dimensions are
handled accurately.

To enable OpenMP in Rcpp chunks, we use `// [[Rcpp::plugins(openmp)]]` (or in a
package, `$(SHLIB_OPENMP_CXXFLAGS)` in `src/Makevars`), and detect physical
cores via `parallel::detectCores(logical = FALSE)`:


{% highlight r %}
detected_cores <- parallel::detectCores(logical = FALSE)
cores <- if (is.na(detected_cores)) 1L else detected_cores
{% endhighlight %}




{% highlight rcpp %}
// [[Rcpp::depends(RcppArmadillo)]]
// [[Rcpp::plugins(openmp)]]
#include <RcppArmadillo.h>
#include <omp.h>

static double const log2pi = std::log(2.0 * M_PI);

// [[Rcpp::export]]
arma::vec dmvnrm_arma_2013(arma::mat x,
                           arma::rowvec mean,
                           arma::mat sigma,
                           bool logd = false) {
    using arma::uword;
    uword const n = x.n_rows,
             xdim = x.n_cols;
    arma::vec out(n);
    arma::mat rooti = arma::trans(arma::inv(trimatu(arma::chol(sigma))));
    double rootisum = arma::sum(log(rooti.diag()));
    double constants = -(double)xdim / 2.0 * log2pi;

    for (uword i = 0; i < n; i++) {
        arma::vec z = rooti * arma::trans(x.row(i) - mean);
        out(i)      = constants - 0.5 * arma::sum(z % z) + rootisum;
    }

    if (logd)
        return out;
    return exp(out);
}

// [[Rcpp::export]]
arma::vec dmvnrm_arma_mc_2013(arma::mat x,
                              arma::rowvec mean,
                              arma::mat sigma,
                              bool logd = false,
                              int cores = 1) {
    using arma::uword;
    omp_set_num_threads(cores);
    uword const n = x.n_rows,
             xdim = x.n_cols;
    arma::vec out(n);
    arma::mat rooti = arma::trans(arma::inv(trimatu(arma::chol(sigma))));
    double rootisum = arma::sum(log(rooti.diag()));
    double constants = -(double)xdim / 2.0 * log2pi;

    #pragma omp parallel for schedule(static)
    for (uword i = 0; i < n; i++) {
        arma::vec z = rooti * arma::trans(x.row(i) - mean);
        out(i)      = constants - 0.5 * arma::sum(z % z) + rootisum;
    }

    if (logd)
        return out;
    return exp(out);
}

arma::vec Mahalanobis_2013(arma::mat x, arma::rowvec center, arma::mat cov) {
    arma::uword const n = x.n_rows;
    arma::mat x_cen;
    x_cen.copy_size(x);
    for (arma::uword i = 0; i < n; i++) {
        x_cen.row(i) = x.row(i) - center;
    }
    return sum((x_cen * cov.i()) % x_cen, 1);
}

// [[Rcpp::export]]
arma::vec dmvnorm_arma_2013(arma::mat x,
                            arma::rowvec mean,
                            arma::mat sigma,
                            bool logd = false) {
    arma::vec distval = Mahalanobis_2013(x, mean, sigma);
    double logdet = sum(arma::log(arma::eig_sym(sigma)));
    arma::vec logretval = -((x.n_cols * log2pi + logdet + distval) / 2.0);

    if (logd)
        return logretval;
    return exp(logretval);
}
{% endhighlight %}

### 2020 Implementations (Triangular Multiply & Reduced Allocations)

In 2020, Benjamin Christoffersen improved the 2013 functions by:

1. Avoiding transposing `rooti` and declaring `z` outside the loop.
2. Using `const &` parameters and `arma::dot(z, z)` instead of `arma::sum(z % z)`.
3. Adding `inplace_tri_mat_mult` (a C++ equivalent of BLAS `dtrmv`) to exploit
   the upper-triangular structure of `rooti` directly (`dmvnrm_arma_fast_2020`
   and `dmvnrm_arma_mc_2020`).
4. Rewriting `Mahalanobis` (`dmvnorm_arma_2020`) using `each_col()`, in-place
   `arma::solve()` with `trimatl(chol(cov).t())`, and `for_each()`.


{% highlight rcpp %}
// [[Rcpp::depends(RcppArmadillo)]]
// [[Rcpp::plugins(openmp)]]
#include <RcppArmadillo.h>
#include <omp.h>

static double const log2pi = std::log(2.0 * M_PI);

// [[Rcpp::export]]
arma::vec dmvnrm_arma_2020(arma::mat const &x,
                           arma::rowvec const &mean,
                           arma::mat const &sigma,
                           bool const logd = false) {
    using arma::uword;
    uword const n = x.n_rows,
             xdim = x.n_cols;
    arma::vec out(n);
    arma::mat const rooti = arma::inv(trimatu(arma::chol(sigma)));
    double const rootisum = arma::sum(log(rooti.diag())),
                constants = -(double)xdim / 2.0 * log2pi,
              other_terms = rootisum + constants;

    arma::rowvec z;
    for (uword i = 0; i < n; i++) {
        z      = (x.row(i) - mean) * rooti;
        out(i) = other_terms - 0.5 * arma::dot(z, z);
    }

    if (logd)
        return out;
    return exp(out);
}

/* C++ version of the dtrmv BLAS function (static inline, so that it is still
   inlined now that two functions in this chunk call it) */
static inline void inplace_tri_mat_mult(arma::rowvec &x, arma::mat const &trimat) {
    arma::uword const n = trimat.n_cols;

    for (unsigned j = n; j-- > 0;) {
        double tmp(0.);
        for (unsigned i = 0; i <= j; ++i)
            tmp += trimat.at(i, j) * x[i];
        x[j] = tmp;
    }
}

// [[Rcpp::export]]
arma::vec dmvnrm_arma_fast_2020(arma::mat const &x,
                                arma::rowvec const &mean,
                                arma::mat const &sigma,
                                bool const logd = false) {
    using arma::uword;
    uword const n = x.n_rows,
             xdim = x.n_cols;
    arma::vec out(n);
    arma::mat const rooti = arma::inv(trimatu(arma::chol(sigma)));
    double const rootisum = arma::sum(log(rooti.diag())),
                constants = -(double)xdim / 2.0 * log2pi,
              other_terms = rootisum + constants;

    arma::rowvec z;
    for (uword i = 0; i < n; i++) {
        z = (x.row(i) - mean);
        inplace_tri_mat_mult(z, rooti);
        out(i) = other_terms - 0.5 * arma::dot(z, z);
    }

    if (logd)
        return out;
    return exp(out);
}

// [[Rcpp::export]]
arma::vec dmvnrm_arma_mc_2020(arma::mat const &x,
                              arma::rowvec const &mean,
                              arma::mat const &sigma,
                              bool const logd = false,
                              int const cores = 1) {
    using arma::uword;
    omp_set_num_threads(cores);
    uword const n = x.n_rows,
             xdim = x.n_cols;
    arma::vec out(n);
    arma::mat const rooti = arma::inv(trimatu(arma::chol(sigma)));
    double const rootisum = arma::sum(log(rooti.diag())),
                constants = -(double)xdim / 2.0 * log2pi,
              other_terms = rootisum + constants;

    arma::rowvec z;
    #pragma omp parallel for schedule(static) private(z)
    for (uword i = 0; i < n; i++) {
        z = (x.row(i) - mean);
        inplace_tri_mat_mult(z, rooti);
        out(i) = other_terms - 0.5 * arma::dot(z, z);
    }

    if (logd)
        return out;
    return exp(out);
}

arma::vec Mahalanobis_2020(arma::mat const &x,
                           arma::vec const &center,
                           arma::mat const &cov) {
    arma::mat x_cen = x.t();
    x_cen.each_col() -= center;
    arma::solve(x_cen, arma::trimatl(chol(cov).t()), x_cen);
    x_cen.for_each([](arma::mat::elem_type &val) { val = val * val; });
    return arma::sum(x_cen, 0).t();
}

// [[Rcpp::export]]
arma::vec dmvnorm_arma_2020(arma::mat const &x,
                            arma::vec const &mean,
                            arma::mat const &sigma,
                            bool const logd = false) {
    arma::vec const distval = Mahalanobis_2020(x, mean, sigma);
    double const logdet = sum(arma::log(arma::eig_sym(sigma)));
    arma::vec const logretval =
        -((x.n_cols * log2pi + logdet + distval) / 2.0);

    if (logd)
        return logretval;
    return exp(logretval);
}
{% endhighlight %}

### 2026 Implementations (Zero-Copy Views, Column-Major Blocking, & Register Tiling)

Can we beat the 2020 OpenMP implementation without resorting to
architecture-specific SIMD intrinsics? Profiling `dmvnrm_arma_mc_2020` on a
`900,000 x 8` matrix reveals four opportunities that remain hidden at first
glance:

1. **Copying the result (the input is already free):** RcppArmadillo maps a
   `const arma::mat &` argument straight onto R's memory, so the 2020
   signatures read `X` without copying it; only the by-value `arma::mat x` of
   the 2013 signatures copies all 57.6 MB on entry. The return value is a
   different story: returning an `arma::vec` allocates the result twice and
   copies its 7.2 MB into a fresh R object on a single thread (an `n x 1`
   matrix, which is why the checks at the end call `drop()`). Allocating the
   result in R with `Rcpp::NumericVector(Rcpp::no_init(n))` and wrapping it in
   an Armadillo view `arma::vec(out.begin(), n, false, true)` keeps Armadillo's
   R-like API while writing directly into R's memory.
2. **Column-major memory layout:** R and Armadillo store matrices column by
   column. Iterating row-wise (`x.row(i)`) jumps `n * 8` bytes (7.2 MB) between
   adjacent entries of a row. Processing small contiguous **row blocks**
   (`B = 256` rows, fitting in L1/L2 cache) lets us stream stride-1
   down each column.
3. **Block-wise centering & fused `exp()`:** Instead of materializing
   `x.row(i) - mean` one row at a time, we subtract the mean from each block
   once, while its columns are in cache. (It is tempting to skip the
   subtraction altogether: since
   `(x_i - mean) * rooti = x_i * rooti - mean * rooti`, one could precompute
   `mean * rooti` once. But that subtracts two large, nearly equal numbers
   whenever the mean is large relative to the spread of the data and costs
   several digits of accuracy; centering first is nearly free and keeps full
   precision.) Moving `exp()` inside the parallel block loop avoids a second
   pass over the output vector and the temporary that pass needs. (Armadillo
   already spreads a large `exp(out)` over several threads, so the saving is
   the extra pass rather than the threading.)
4. **Register tiling & vectorizable `exp()` (AI-assisted micro-kernel):** In
   `dmvnrm_arma_AI_2026`, we push one tier further (still portable C++ with no
   CPU intrinsics, only the widely supported `__restrict__` and
   `#pragma omp simd` hints) by tiling 4 rows by 4 columns of `rooti` so
   intermediate accumulators stay in CPU registers (avoiding L1 write-backs)
   and using a vectorizable `exp()` (`exp_block_fast`: Cody-Waite range
   reduction plus a degree-12 Taylor polynomial, within a few ULP of
   `std::exp`) for normal finite log-densities (falling back to `std::exp` for
   subnormals, overflow, or non-finite inputs). Notice that unlike
   `dmvnrm_arma_2026`, this code is substantially harder for most human
   developers to read or write by hand; we return to that trade-off below.

Writing directly into an R vector avoids a result copy, while working on blocks
of rows lets the inner loops walk contiguous values in each column. The benefit
of each change depends on the matrix dimensions, thread count, and hardware.

Both 2026 functions also gate OpenMP on problem size, so small MCMC batches
never pay thread-pool overhead, and check the dimensions of `mean` and `sigma`
up front, since code that indexes blocks of memory directly would otherwise
read out of bounds rather than raise an error.

First, we can measure these copies directly. Each function below copies the
first column of a nonempty input matrix into a new result vector, so all three
do the same useful work:


{% highlight rcpp %}
// [[Rcpp::depends(RcppArmadillo)]]
#include <RcppArmadillo.h>
#include <algorithm>

// 2013-style signature: by-value input (copied), arma::vec result (copied)
// [[Rcpp::export]]
arma::vec overhead_by_value(arma::mat x) {
    arma::vec out(x.n_rows, arma::fill::none);
    std::copy_n(x.colptr(0), x.n_rows, out.begin());
    return out;
}

// 2020-style signature: const-reference input (free), arma::vec result (copied)
// [[Rcpp::export]]
arma::vec overhead_arma_return(arma::mat const &x) {
    arma::vec out(x.n_rows, arma::fill::none);
    std::copy_n(x.colptr(0), x.n_rows, out.begin());
    return out;
}

// 2026-style signature: const-reference input (free), result allocated in R
// [[Rcpp::export]]
Rcpp::NumericVector overhead_none(arma::mat const &x) {
    Rcpp::NumericVector out(Rcpp::no_init(x.n_rows));
    std::copy_n(x.colptr(0), x.n_rows, out.begin());
    return out;
}
{% endhighlight %}

#### Reading the 4-by-4 loop

For one centered observation `y` with four variables, we want `z = y %*% rooti`.
Since `rooti` is upper triangular, the first value of `y` contributes to all
four outputs, the second to the last three, and so on. We can write the same
product in R by taking one input at a time:


{% highlight r %}
z <- numeric(4)
for (k in 1:4) {
    j <- k:4
    z[j] <- z[j] + y[k] * rooti[k, j]
}
{% endhighlight %}

Now imagine doing this for four observations at once. In the C++ code, `z0`
holds the first output for all four observations, `z1` holds the second, and so
on. R stores those four observations next to each other within each input
column. The compiler can load them together and reuse the centered values across
several outputs while keeping the running sums in registers. This is called
**register blocking**.

The three short loops labeled "Upper-triangular corner" are the last three steps
of our R example. Once all four outputs are ready, we add their squares to `q`.
We never need to store the full transformed matrix.

The faster exponential is a separate optimization. We write
`exp(x) = 2^k * exp(r)`, choosing `k` so that `abs(r) <= log(2) / 2`. That
leaves a small interval where a polynomial works well. When we request
log-densities, the code skips this step entirely.

Now we define both 2026 implementations: `dmvnrm_arma_2026` (short, idiomatic,
R-like RcppArmadillo) and `dmvnrm_arma_AI_2026` (AI-assisted register-blocked
portable C++ with RcppArmadillo Cholesky decomposition):


{% highlight rcpp %}
// [[Rcpp::depends(RcppArmadillo)]]
// [[Rcpp::plugins(openmp)]]
#include <RcppArmadillo.h>
#include <cmath>
#include <cstdint>
#include <cstring>

static double const log2pi = std::log(2.0 * M_PI);

// Both functions below index blocks of memory directly, so a mean or sigma of
// the wrong size must be caught here rather than read out of bounds
static inline void check_dims(arma::mat const &x,
                              arma::rowvec const &mean,
                              arma::mat const &sigma) {
    if (mean.n_elem != x.n_cols)
        Rcpp::stop("length(mean) must equal ncol(x)");
    if (sigma.n_rows != x.n_cols || sigma.n_cols != x.n_cols)
        Rcpp::stop("sigma must be a square matrix of dimension ncol(x)");
}

// Idiomatic, R-like RcppArmadillo with column-major blocking and no copies
// of the input or the result
// [[Rcpp::export]]
Rcpp::NumericVector dmvnrm_arma_2026(arma::mat const &x,
                                     arma::rowvec const &mean,
                                     arma::mat const &sigma,
                                     bool const logd = false,
                                     int const cores = 1) {
    using arma::uword;
    check_dims(x, mean, sigma);
    uword const n = x.n_rows, d = x.n_cols;

    // Allocate the result in R and let Armadillo write straight into it
    Rcpp::NumericVector out(Rcpp::no_init(n));
    arma::vec out_v(out.begin(), n, false, true);

    arma::mat const rooti = arma::inv(arma::trimatu(arma::chol(sigma)));
    double const other_terms = arma::sum(arma::log(rooti.diag()))
                               - 0.5 * static_cast<double>(d) * log2pi;

    constexpr uword B = 256;
    uword const nb = (n + B - 1) / B;
    int const use_cores = (cores > 1 && n * d >= 32768) ? cores : 1;

    #pragma omp parallel if(use_cores > 1) num_threads(use_cores)
    {
        arma::mat xc(B, d);   // centered copy of the current block of rows
        arma::vec q(B), z(B);
        #pragma omp for schedule(static)
        for (uword blk = 0; blk < nb; ++blk) {
            uword const i0 = blk * B;
            uword const len = std::min(B, n - i0);
            uword const i1 = i0 + len - 1;

            for (uword k = 0; k < d; ++k) {
                xc.col(k).head(len) = x.col(k).subvec(i0, i1) - mean[k];
            }

            q.head(len).zeros();
            for (uword j = 0; j < d; ++j) {
                z.head(len) = rooti.at(0, j) * xc.col(0).head(len);
                for (uword k = 1; k <= j; ++k) {
                    z.head(len) += rooti.at(k, j) * xc.col(k).head(len);
                }
                q.head(len) += arma::square(z.head(len));
            }

            if (logd) {
                out_v.subvec(i0, i1) = other_terms - 0.5 * q.head(len);
            } else {
                out_v.subvec(i0, i1) = arma::exp(other_terms - 0.5 * q.head(len));
            }
        }
    }
    return out;
}

// Vectorizable exp() for a contiguous block, within a few ULP of std::exp:
// writes exp(x) = 2^k * exp(r) with |r| <= ln(2)/2 using Cody-Waite range
// reduction and a degree-12 Taylor polynomial, falling back to std::exp for
// edge cases.
static inline void exp_block_fast(double const* __restrict__ in,
                                  double* __restrict__ out,
                                  int const len) {
    constexpr double INV_LN2 = 1.44269504088896340736;
    constexpr double LN2_HI  = 6.93147180369123816490e-01;
    constexpr double LN2_LO  = 1.90821492927058770002e-10;
    constexpr double MAGIC   = 6755399441055744.0; // 1.5 * 2^52 (fast round-to-int)
    constexpr double c2  = 0.5, c3 = 1.0/6.0, c4 = 1.0/24.0, c5 = 1.0/120.0,
                     c6  = 1.0/720.0, c7 = 1.0/5040.0, c8 = 1.0/40320.0,
                     c9  = 1.0/362880.0, c10 = 1.0/3628800.0,
                     c11 = 1.0/39916800.0, c12 = 1.0/479001600.0;

    // Fast path requires every value to stay in normal finite double range
    bool all_normal = true;
    for (int b = 0; b < len; ++b) {
        double const v = in[b];
        if (!(v >= -708.0 && v <= 709.0)) { all_normal = false; break; }
    }
    if (all_normal) {
        #pragma omp simd
        for (int b = 0; b < len; ++b) {
            double const x = in[b];
            // Round x / ln(2) to nearest integer k and construct 2^k in IEEE-754 bits
            double const s = x * INV_LN2 + MAGIC;
            double const kd = s - MAGIC;
            uint64_t s_bits;
            std::memcpy(&s_bits, &s, sizeof(s_bits));
            uint64_t const pow2k_bits = (s_bits + 1023ULL) << 52;
            double pow2k;
            std::memcpy(&pow2k, &pow2k_bits, sizeof(pow2k));

            // Reduced argument r = x - k * ln(2), then exp(r) via Estrin's scheme
            double const r  = (x - kd * LN2_HI) - kd * LN2_LO;
            double const r2 = r * r, r4 = r2 * r2, r8 = r4 * r4;
            double const q0 = (1.0 + r) + r2 * (c2 + c3 * r);
            double const q1 = (c4 + c5 * r) + r2 * (c6 + c7 * r);
            double const q2 = (c8 + c9 * r) + r2 * (c10 + c11 * r);
            out[b] = ((q0 + r4 * q1) + r8 * (q2 + r4 * c12)) * pow2k;
        }
    } else {
        // Exact fallback for subnormals, overflow, NaN, or Inf
        for (int b = 0; b < len; ++b) {
            double const x = in[b];
            out[b] = (x < -745.1332191019412) ? 0.0 : std::exp(x);
        }
    }
}

// Register-blocked portable C++ + RcppArmadillo (zero CPU intrinsics):
// processes B = 256 rows per cache block in V = 4-row micro-tiles, tiling
// 4 columns of rooti at a time so z0..z3 stay in CPU registers.
// [[Rcpp::export]]
Rcpp::NumericVector dmvnrm_arma_AI_2026(arma::mat const &x,
                                        arma::rowvec const &mean,
                                        arma::mat const &sigma,
                                        bool const logd = false,
                                        int const cores = 1) {
    check_dims(x, mean, sigma);
    int const n = static_cast<int>(x.n_rows), d = static_cast<int>(x.n_cols);
    Rcpp::NumericVector out(Rcpp::no_init(n));
    if (n == 0) return out;

    arma::mat const rooti = arma::inv(arma::trimatu(arma::chol(sigma)));
    double const other_terms = arma::sum(arma::log(rooti.diag()))
                               - 0.5 * static_cast<double>(d) * log2pi;

    double const* xptr = x.memptr();
    double* optr = out.begin();
    double const* uptr = rooti.memptr();
    double const* mptr = mean.memptr();

    constexpr int B = 256, V = 4;
    int const nb = (n + B - 1) / B;
    int const use_cores = (cores > 1 && static_cast<int64_t>(n) * d >= 32768) ? cores : 1;

    #pragma omp parallel for schedule(static) if(use_cores > 1) num_threads(use_cores)
    for (int blk = 0; blk < nb; ++blk) {
        int const i0 = blk * B;
        int const len = (i0 + B <= n) ? B : (n - i0);
        alignas(64) double qbuf[B];

        // Main loop: V = 4 contiguous rows at a time
        int b = 0;
        for (; b + V <= len; b += V) {
            double q[V] = {0.0, 0.0, 0.0, 0.0};
            int j = 0;
            // 4-column tile of upper-triangular rooti: load and center each
            // x[, k] once, accumulate into z0..z3 in registers, then add
            // squares to q
            for (; j + 3 < d; j += 4) {
                double const* uc0 = uptr + static_cast<size_t>(j) * d;
                double const* uc1 = uc0 + d;
                double const* uc2 = uc1 + d;
                double const* uc3 = uc2 + d;
                double z0[V] = {0.0, 0.0, 0.0, 0.0}, z1[V] = {0.0, 0.0, 0.0, 0.0},
                       z2[V] = {0.0, 0.0, 0.0, 0.0}, z3[V] = {0.0, 0.0, 0.0, 0.0};
                for (int k = 0; k <= j; ++k) {
                    double const a0 = uc0[k], a1 = uc1[k], a2 = uc2[k], a3 = uc3[k];
                    double const mk = mptr[k];
                    double const* __restrict__ xk = xptr + static_cast<size_t>(k) * n + i0 + b;
                    for (int v = 0; v < V; ++v) {
                        double const xv = xk[v] - mk;
                        z0[v] += a0 * xv; z1[v] += a1 * xv;
                        z2[v] += a2 * xv; z3[v] += a3 * xv;
                    }
                }
                // Upper-triangular corner for k = j+1, j+2, j+3
                {
                    double const a1 = uc1[j + 1], a2 = uc2[j + 1], a3 = uc3[j + 1];
                    double const mk = mptr[j + 1];
                    double const* __restrict__ xk = xptr + static_cast<size_t>(j + 1) * n + i0 + b;
                    for (int v = 0; v < V; ++v) {
                        double const xv = xk[v] - mk;
                        z1[v] += a1 * xv; z2[v] += a2 * xv; z3[v] += a3 * xv;
                    }
                }
                {
                    double const a2 = uc2[j + 2], a3 = uc3[j + 2];
                    double const mk = mptr[j + 2];
                    double const* __restrict__ xk = xptr + static_cast<size_t>(j + 2) * n + i0 + b;
                    for (int v = 0; v < V; ++v) {
                        double const xv = xk[v] - mk;
                        z2[v] += a2 * xv; z3[v] += a3 * xv;
                    }
                }
                {
                    double const a3 = uc3[j + 3];
                    double const mk = mptr[j + 3];
                    double const* __restrict__ xk = xptr + static_cast<size_t>(j + 3) * n + i0 + b;
                    for (int v = 0; v < V; ++v) {
                        z3[v] += a3 * (xk[v] - mk);
                        q[v] += z0[v]*z0[v] + z1[v]*z1[v] + z2[v]*z2[v] + z3[v]*z3[v];
                    }
                }
            }
            // Remainder columns (when d is not a multiple of 4)
            for (; j < d; ++j) {
                double const* uc0 = uptr + static_cast<size_t>(j) * d;
                double z0[V] = {0.0, 0.0, 0.0, 0.0};
                for (int k = 0; k <= j; ++k) {
                    double const a0 = uc0[k];
                    double const mk = mptr[k];
                    double const* __restrict__ xk = xptr + static_cast<size_t>(k) * n + i0 + b;
                    for (int v = 0; v < V; ++v) z0[v] += a0 * (xk[v] - mk);
                }
                for (int v = 0; v < V; ++v) q[v] += z0[v] * z0[v];
            }
            for (int v = 0; v < V; ++v) qbuf[b + v] = other_terms - 0.5 * q[v];
        }
        // Scalar tail for remaining rows (< 4)
        for (; b < len; ++b) {
            double q = 0.0;
            for (int j = 0; j < d; ++j) {
                double const* ucol = uptr + static_cast<size_t>(j) * d;
                double z = 0.0;
                for (int k = 0; k <= j; ++k)
                    z += ucol[k] * (xptr[static_cast<size_t>(k) * n + i0 + b] - mptr[k]);
                q += z * z;
            }
            qbuf[b] = other_terms - 0.5 * q;
        }

        double* __restrict__ ob = optr + i0;
        if (logd) {
            std::memcpy(ob, qbuf, static_cast<size_t>(len) * sizeof(double));
        } else {
            exp_block_fast(qbuf, ob, len);
        }
    }
    return out;
}
{% endhighlight %}

Because `dmvnrm_arma_AI_2026` is written in register-blocked plain C++ with
stride-1 inner loops, modern compilers can auto-vectorize it automatically:
compiling the exact same code with `-O3 -march=native` unlocks AVX2/FMA or NEON
instructions without hand-written intrinsics.

### Benchmarks

We simulate the classic `n = 900,000, d = 8` dataset first, and define a small
helper to display speedups relative to current `mvtnorm::dmvnorm()` (`1.0x`)
alongside the requested thread count (`cores`) as clean Markdown tables via
`knitr::kable()`.

These benchmarks ran on x86_64, AMD Ryzen 9 9950X 16-Core Processor (32 cores detected). For multicore runs we
requested 32 OpenMP threads. The `cores` column reports the requested
thread count for each function's main loop. Where OpenMP is available,
RcppArmadillo compiles with it enabled, and Armadillo then spreads large
element-wise operations over several threads on its own. That includes the final
`exp(out)` of the 2013 and 2020 functions, so with `log = FALSE` their
`cores = 1` rows are not strictly single-threaded. The 2026 functions apply
`exp()` block by block inside their own loop and use only the threads requested.
CPU architecture, compiler settings, BLAS/Armadillo threading, and system load
all affect timings, so your mileage may vary (YMMV):


{% highlight r %}
set.seed(123)
sigma <- bayesm::rwishart(10, diag(8))$IW
means <- rnorm(8)
X     <- mvtnorm::rmvnorm(900000, means, sigma)

require(rbenchmark)
{% endhighlight %}



<pre class="output">
Loading required package: rbenchmark
</pre>



{% highlight r %}
format_bench <- function(res, n_cores = cores, ref = "dmvnorm") {
    ref_time <- res$elapsed[res$test == ref]
    out <- data.frame(
        implementation = sub("_(1c|mc)$", "", res$test),
        cores          = ifelse(grepl("(^|_)mc($|_)", res$test), n_cores, 1L),
        replications   = res$replications,
        elapsed        = res$elapsed,
        speedup        = sprintf("%.1fx", ref_time / res$elapsed),
        stringsAsFactors = FALSE
    )
    out <- out[order(out$elapsed), ]
    rownames(out) <- NULL
    knitr::kable(out, align = c("l", "r", "r", "r", "r"))
}
{% endhighlight %}

First, let us compare the three copy-overhead functions on `X`. All three copy
the first column of `X` into a new output vector, so differences in elapsed time
reflect the extra cost of passing the matrix by value and returning an Armadillo
vector through Rcpp:


{% highlight r %}
ov <- benchmark(
    by_value_in_arma_out  = overhead_by_value(X),
    const_ref_in_arma_out = overhead_arma_return(X),
    const_ref_in_rcpp_out = overhead_none(X),
    order = "elapsed", replications = 100
)[, 1:3]
rownames(ov) <- NULL
knitr::kable(ov, align = c("l", "r", "r"))
{% endhighlight %}



|test                  | replications| elapsed|
|:---------------------|------------:|-------:|
|const_ref_in_rcpp_out |          100|   0.114|
|const_ref_in_arma_out |          100|   0.133|
|by_value_in_arma_out  |          100|   1.219|

Now we run the classic `n = 900,000, d = 8` benchmark (`log = FALSE`) across all
implementations from 2013 through 2026:


{% highlight r %}
res_d8 <- benchmark(
    dmvnorm                = mvtnorm::dmvnorm(X, means, sigma, log = FALSE),
    dMvn                   = dMvn(X, means, sigma, log = FALSE),
    dmvnorm_arma_2013      = dmvnorm_arma_2013(X, means, sigma, FALSE),
    dmvnrm_arma_2013       = dmvnrm_arma_2013(X, means, sigma, FALSE),
    dmvnrm_arma_mc_2013    = dmvnrm_arma_mc_2013(X, means, sigma, FALSE, cores),
    dmvnorm_arma_2020      = dmvnorm_arma_2020(X, means, sigma, FALSE),
    dmvnrm_arma_2020       = dmvnrm_arma_2020(X, means, sigma, FALSE),
    dmvnrm_arma_fast_2020  = dmvnrm_arma_fast_2020(X, means, sigma, FALSE),
    dmvnrm_arma_mc_2020    = dmvnrm_arma_mc_2020(X, means, sigma, FALSE, cores),
    dmvnrm_arma_2026_1c    = dmvnrm_arma_2026(X, means, sigma, FALSE, 1L),
    dmvnrm_arma_2026_mc    = dmvnrm_arma_2026(X, means, sigma, FALSE, cores),
    dmvnrm_arma_AI_2026_1c = dmvnrm_arma_AI_2026(X, means, sigma, FALSE, 1L),
    dmvnrm_arma_AI_2026_mc = dmvnrm_arma_AI_2026(X, means, sigma, FALSE, cores),
    replications = 50
)
format_bench(res_d8)
{% endhighlight %}



|implementation        | cores| replications| elapsed| speedup|
|:---------------------|-----:|------------:|-------:|-------:|
|dmvnrm_arma_2026      |    32|           50|   0.113|   37.0x|
|dmvnrm_arma_AI_2026   |    32|           50|   0.124|   33.7x|
|dmvnrm_arma_mc_2020   |    32|           50|   0.257|   16.2x|
|dmvnrm_arma_AI_2026   |     1|           50|   0.471|    8.9x|
|dmvnrm_arma_2026      |     1|           50|   0.538|    7.8x|
|dmvnrm_arma_fast_2020 |     1|           50|   0.857|    4.9x|
|dmvnrm_arma_mc_2013   |    32|           50|   1.123|    3.7x|
|dmvnrm_arma_2020      |     1|           50|   1.565|    2.7x|
|dmvnrm_arma_2013      |     1|           50|   2.170|    1.9x|
|dMvn                  |     1|           50|   2.612|    1.6x|
|dmvnorm_arma_2020     |     1|           50|   2.882|    1.4x|
|dmvnorm_arma_2013     |     1|           50|   3.691|    1.1x|
|dmvnorm               |     1|           50|   4.176|    1.0x|

In MCMC and maximum-likelihood estimation, we typically evaluate log-densities
(`log = TRUE`) and often work in higher dimensions. At `n = 20,000, d = 100`,
arithmetic intensity grows as `O(d^2)` while memory traffic grows only as
`O(d)`, and dropping `exp()` isolates the linear-algebra and cache-locality
differences between the fastest implementations:


{% highlight r %}
set.seed(123)
d_hi     <- 100L
sigma_hi <- bayesm::rwishart(d_hi + 2L, diag(d_hi))$IW
means_hi <- rnorm(d_hi)
X_hi     <- mvtnorm::rmvnorm(20000, means_hi, sigma_hi)

res_d100_log <- benchmark(
    dmvnorm                = mvtnorm::dmvnorm(X_hi, means_hi, sigma_hi, log = TRUE),
    dMvn                   = dMvn(X_hi, means_hi, sigma_hi, log = TRUE),
    dmvnrm_arma_fast_2020  = dmvnrm_arma_fast_2020(X_hi, means_hi, sigma_hi, TRUE),
    dmvnrm_arma_mc_2020    = dmvnrm_arma_mc_2020(X_hi, means_hi, sigma_hi, TRUE, cores),
    dmvnrm_arma_2026_1c    = dmvnrm_arma_2026(X_hi, means_hi, sigma_hi, TRUE, 1L),
    dmvnrm_arma_2026_mc    = dmvnrm_arma_2026(X_hi, means_hi, sigma_hi, TRUE, cores),
    dmvnrm_arma_AI_2026_1c = dmvnrm_arma_AI_2026(X_hi, means_hi, sigma_hi, TRUE, 1L),
    dmvnrm_arma_AI_2026_mc = dmvnrm_arma_AI_2026(X_hi, means_hi, sigma_hi, TRUE, cores),
    replications = 50
)
format_bench(res_d100_log)
{% endhighlight %}



|implementation        | cores| replications| elapsed| speedup|
|:---------------------|-----:|------------:|-------:|-------:|
|dmvnrm_arma_2026      |    32|           50|   0.064|   10.1x|
|dmvnrm_arma_AI_2026   |    32|           50|   0.102|    6.4x|
|dmvnrm_arma_mc_2020   |    32|           50|   0.239|    2.7x|
|dmvnrm_arma_AI_2026   |     1|           50|   0.441|    1.5x|
|dMvn                  |     1|           50|   0.574|    1.1x|
|dmvnrm_arma_2026      |     1|           50|   0.627|    1.0x|
|dmvnorm               |     1|           50|   0.649|    1.0x|
|dmvnrm_arma_fast_2020 |     1|           50|   1.535|    0.4x|

### Takeaways

Comparing the progression from 2013 to 2026 highlights two distinct layers of
optimization:

- **Start with `dmvnrm_arma_2026`:** Writing the result straight into R's
  memory, centering and walking column-major blocks, and moving `exp()` inside
  the OpenMP loop keeps the code short, idiomatic, and close to Armadillo
  notation so it is easy to adapt. Compare it with the 2020 OpenMP version on a
  workload representative of your application and hardware.
- **Consider `dmvnrm_arma_AI_2026` when evaluation time matters:** Register
  tiling and `exp_block_fast` are noticeably harder to read than idiomatic
  RcppArmadillo, but can improve throughput further whenever compute rather than
  memory bandwidth is the bottleneck (for example on a single core or at higher
  dimensions). Note that the log-density benchmark skips the exponential, so any
  gains there come from the tiled linear algebra and memory layout. Always check
  both speed and numerical accuracy on your target machine.
- **A candid note on AI-assisted optimization:** Historically, getting beyond
  mathematical and statistical insights (such as Cholesky factorization and
  triangular solves) into hand-tuned register blocking and IEEE-754 polynomial
  approximations required specialized systems-programming work that was rarely
  worth doing by hand for a statistical routine. Being open about the workflow
  here: `dmvnrm_arma_AI_2026` and `exp_block_fast` were developed and profiled
  using Gemini 4 Neon (High) in Google Antigravity, then cross-checked and
  refined with Claude Fable-5.2 and GPT-6.3-Astra (the latter also helping with
  the 4-by-4 register-blocking walkthrough above). Beyond algorithmic
  optimization grounded in math and statistics, AI can push low-level C++
  performance significantly further, provided every optimization is backed by
  thorough numerical verification against a trusted reference implementation.

### Verification

Lastly, we verify that every implementation matches `mvtnorm::dmvnorm()` across
both benchmarks (`d = 8, log = FALSE` and `d = 100, log = TRUE`):


{% highlight r %}
truth_d8       <- mvtnorm::dmvnorm(X, means, sigma, log = FALSE)
truth_d100_log <- mvtnorm::dmvnorm(X_hi, means_hi, sigma_hi, log = TRUE)

all(
    isTRUE(all.equal(truth_d8, dMvn(X, means, sigma, FALSE))),
    isTRUE(all.equal(truth_d8, drop(dmvnorm_arma_2013(X, means, sigma, FALSE)))),
    isTRUE(all.equal(truth_d8, drop(dmvnrm_arma_2013(X, means, sigma, FALSE)))),
    isTRUE(all.equal(truth_d8, drop(dmvnrm_arma_mc_2013(X, means, sigma, FALSE, cores)))),
    isTRUE(all.equal(truth_d8, drop(dmvnorm_arma_2020(X, means, sigma, FALSE)))),
    isTRUE(all.equal(truth_d8, drop(dmvnrm_arma_2020(X, means, sigma, FALSE)))),
    isTRUE(all.equal(truth_d8, drop(dmvnrm_arma_fast_2020(X, means, sigma, FALSE)))),
    isTRUE(all.equal(truth_d8, drop(dmvnrm_arma_mc_2020(X, means, sigma, FALSE, cores)))),
    isTRUE(all.equal(truth_d8, dmvnrm_arma_2026(X, means, sigma, FALSE, cores))),
    isTRUE(all.equal(truth_d8, dmvnrm_arma_AI_2026(X, means, sigma, FALSE, cores))),
    isTRUE(all.equal(truth_d100_log, dmvnrm_arma_2026(X_hi, means_hi, sigma_hi, TRUE, cores))),
    isTRUE(all.equal(truth_d100_log, dmvnrm_arma_AI_2026(X_hi, means_hi, sigma_hi, TRUE, cores)))
)
{% endhighlight %}



<pre class="output">
[1] TRUE
</pre>

Both benchmark shapes are multiples of 4 in `n` and `d`, so they never reach
the row and column remainders of the blocked code. We therefore also check the
2026 functions on awkward shapes, with and without `log`, on one and on all
cores (`n = 5003` is large enough to pass the OpenMP gate):


{% highlight r %}
check_shape <- function(n, d, log, n_cores) {
    S   <- crossprod(matrix(rnorm((d + 2) * d), d + 2, d))
    mu  <- rnorm(d)
    Xs  <- mvtnorm::rmvnorm(n, mu, S)
    ref <- mvtnorm::dmvnorm(Xs, mu, S, log = log)
    isTRUE(all.equal(ref, dmvnrm_arma_2026(Xs, mu, S, log, n_cores))) &&
        isTRUE(all.equal(ref, dmvnrm_arma_AI_2026(Xs, mu, S, log, n_cores)))
}
shapes <- expand.grid(n = c(1:9, 255:259, 5003), d = c(1:9, 17),
                      log = c(TRUE, FALSE), n_cores = c(1L, cores))
all(mapply(check_shape, shapes$n, shapes$d, shapes$log, shapes$n_cores))
{% endhighlight %}



<pre class="output">
[1] TRUE
</pre>

Finally, two cases the benchmark data cannot reveal: a mean that is large
relative to the spread of the data (where log-densities should still agree to
many more digits than `all.equal()`'s default tolerance), and far-tail points
whose density is subnormal or underflows to zero, which take the `std::exp`
fallback of `exp_block_fast`:


{% highlight r %}
mu_far <- c(170, 70000)
S_far  <- matrix(c(1, 0.5, 0.5, 1), 2) * 1e-4
X_far  <- rbind(mvtnorm::rmvnorm(1001, mu_far, S_far),
                mu_far + c(0.19, -0.19),   # subnormal density
                mu_far + c(0.40, -0.40))   # density underflows to 0
truth_far_log <- mvtnorm::dmvnorm(X_far, mu_far, S_far, log = TRUE)
truth_far     <- mvtnorm::dmvnorm(X_far, mu_far, S_far, log = FALSE)

got_far_2026 <- dmvnrm_arma_2026(X_far, mu_far, S_far, FALSE)
got_far_AI   <- dmvnrm_arma_AI_2026(X_far, mu_far, S_far, FALSE)

# Check the subnormal and exact-underflow tail points explicitly, since
# all.equal() on the full vector is scaled by the ~1000 bulk densities
check_tail <- function(actual, expected) {
    ref <- tail(expected, 2L)
    got <- tail(actual, 2L)
    stopifnot(
        ref[1] > 0, ref[1] < .Machine$double.xmin, ref[2] == 0,
        got[1] > 0, got[1] < .Machine$double.xmin,
        abs(got[1] / ref[1] - 1) < 1e-10,
        got[2] == 0
    )
    TRUE
}

all(
    isTRUE(all.equal(truth_far_log, dmvnrm_arma_2026(X_far, mu_far, S_far, TRUE), tolerance = 1e-12)),
    isTRUE(all.equal(truth_far_log, dmvnrm_arma_AI_2026(X_far, mu_far, S_far, TRUE), tolerance = 1e-12)),
    isTRUE(all.equal(truth_far, got_far_2026)),
    isTRUE(all.equal(truth_far, got_far_AI)),
    check_tail(got_far_2026, truth_far),
    check_tail(got_far_AI, truth_far)
)
{% endhighlight %}



<pre class="output">
[1] TRUE
</pre>
