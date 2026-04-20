<script lang="ts">
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';
</script>

<svelte:head>
    <title>Why 20-Decimal Precision Matters | AxelBase Torque Blog</title>
    <meta name="description" content="Explore why displaying torque conversions to twenty decimal places provides maximum accuracy and how it benefits critical engineering applications." />
    <meta property="og:title" content="Why 20-Decimal Precision Matters | AxelBase Torque Blog" />
    <meta property="og:description" content="Explore why displaying torque conversions to twenty decimal places provides maximum accuracy and how it benefits critical engineering applications." />
    <meta property="og:url" content="{base}/blog/posts/post3" />
    <meta property="og:type" content="article" />
    <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout" in:fly={{ y: 20, duration: 800 }}>
    <nav class="breadcrumbs mb-4" aria-label="breadcrumb">
        <a href="{base}/blog">Blog</a>
        <span class="separator">/</span>
        <span class="current">20-Decimal Precision</span>
    </nav>

    <article class="prose-card shadow-lg border-0">
        <header class="post-header text-center">
            <span class="badge rounded-pill mb-3 px-3 py-2" style="background: var(--brand-chestnut-soft); color: var(--brand-chestnut);">
                High-Intent Engineering
            </span>
            <h1 class="display-5 fw-bold">Why 20-Decimal Precision Matters</h1>
            <div class="post-meta d-flex justify-content-center align-items-center gap-3 mt-3">
                <span class="date-badge">April 20, 2026</span>
                <span class="reading-time">5 min read</span>
            </div>
        </header>
        
        <div class="content-body">
            <p class="lead">In technical environments, the level of decimal precision directly affects the reliability of the final value. While basic converters round off too early, AxelBase prioritizes transparency.</p>
            
            <p>Many basic converters round results to two or four decimal places. While this may suffice for casual use, it falls short in technical environments where every fraction of a unit can influence safety and performance.</p>
            
            <p>This converter displays results to <strong>twenty decimal places</strong> by default. This allows users to observe the complete outcome of the conversion factor without subtle differences being hidden by early rounding.</p>
            
            <h2>The Risk of Premature Rounding</h2>
            <p>Rounding too early in a calculation chain can accumulate small errors. In high-torque applications—such as aerospace fasteners or heavy industrial engines—these accumulated differences may push the applied torque outside the recommended tolerance range.</p>

            <div class="table-responsive my-5">
                <table class="table precision-table shadow-sm">
                    <thead>
                        <tr>
                            <th>Precision Level</th>
                            <th>Value (for 150 Ft-lb)</th>
                            <th>Reliability</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Standard (2 Dec)</td>
                            <td>203.37 Nm</td>
                            <td><span class="text-danger">Approximate</span></td>
                        </tr>
                        <tr>
                            <td>Technical (4 Dec)</td>
                            <td>203.3727 Nm</td>
                            <td><span class="text-warning">Common</span></td>
                        </tr>
                        <tr class="highlighted-row">
                            <td><strong>AxelBase (20 Dec)</strong></td>
                            <td><strong>203.37269224971006 Nm</strong></td>
                            <td><span class="text-success">Exact</span></td>
                        </tr>
                    </tbody>
                </table>
            </div>
            
            <h2>Benefits for Engineers and Technicians</h2>
            <p>Design engineers often work with detailed specifications that require consistent units across international teams. A converter that preserves high precision ensures that values transferred between Foot-pound-based drawings and Newton-meter-based instructions remain faithful to the original intent.</p>
            
            <p>Field technicians benefit during maintenance because they can verify torque wrench settings against precise equivalents. The live bidirectional nature means they can input a value from a service manual in either unit and immediately see the matching value, reducing lookup time and calculation mistakes.</p>
            
            <h2>Supporting Critical Applications</h2>
            <p>In sectors like aerospace, automotive performance tuning, and heavy machinery repair, torque accuracy is non-negotiable. The ability to view and copy high-precision results gives professionals confidence that their assemblies meet exact specifications.</p>
        </div>
        
        <footer class="post-footer">
            <div class="italic-note">
                <svg width="24" height="24" class="me-2" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path></svg>
                Higher precision in conversion translates to higher confidence in application.
            </div>
        </footer>
    </article>
</div>

<style>
    .post-layout {
        max-width: 900px;
    }

    .breadcrumbs {
        font-size: 0.9rem;
        color: #6c757d;
    }
    .breadcrumbs a {
        color: var(--brand-chestnut);
        text-decoration: none;
        font-weight: 600;
    }
    .breadcrumbs .separator {
        margin: 0 10px;
        color: #dee2e6;
    }

    .prose-card {
        background: white;
        border-radius: 32px;
        padding: 4rem;
        line-height: 1.8;
    }

    .post-header h1 {
        color: var(--brand-chestnut);
    }

    .date-badge {
        background: #f8f9fa;
        color: #6c757d;
        padding: 4px 12px;
        border-radius: 8px;
        font-weight: 600;
        font-size: 0.85rem;
    }

    .content-body p {
        color: #444;
        margin-bottom: 1.5rem;
        font-size: 1.1rem;
    }

    .lead {
        font-size: 1.35rem;
        color: #555;
        font-weight: 500;
        margin-bottom: 2.5rem;
    }

    /* Precision Table Styling */
    .precision-table {
        border-collapse: separate;
        border-spacing: 0;
        border-radius: 16px;
        overflow: hidden;
        border: 1px solid #f0f0f0;
    }
    .precision-table thead {
        background: var(--brand-chestnut);
        color: white;
    }
    .precision-table th, .precision-table td {
        padding: 1.2rem;
        vertical-align: middle;
    }
    .highlighted-row {
        background: var(--brand-chestnut-light);
    }

    .italic-note {
        display: flex;
        align-items: center;
        justify-content: center;
        font-style: italic;
        color: #6c757d;
        margin-top: 4rem;
        padding: 2.5rem;
        background: #fcfaf9;
        border: 1px solid var(--brand-chestnut-soft);
        border-radius: 24px;
        text-align: center;
        font-size: 1.15rem;
    }

    @media (max-width: 768px) {
        .prose-card {
            padding: 2rem 1.5rem;
            border-radius: 20px;
        }
        .display-5 {
            font-size: 2.2rem;
        }
        .precision-table {
            font-size: 0.85rem;
        }
    }
</style>