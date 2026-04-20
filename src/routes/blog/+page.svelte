<script lang="ts">
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    const posts = [
        {
            href: '/blog/posts/post1', 
            title: 'Understanding Torque Units: Ft-lb vs Nm', 
            description: 'Explore the fundamental differences between Foot-pounds and Newton-meters, why both units persist in engineering, and when to use each in real-world applications.',
            tag: 'Basics'
        },
        {
            href: '/blog/posts/post2', 
            title: 'The Exact Conversion Factor Explained', 
            description: 'A detailed look at the precise mathematical relationship 1 Ft-lb = 1.3558179483314004 Nm and why high-precision factors matter.',
            tag: 'Math'
        },
        {
            href: '/blog/posts/post3', 
            title: 'Why 20-Decimal Precision Matters', 
            description: 'Discover how small rounding errors affect critical applications and why full 20-decimal accuracy is vital for aerospace and mechanical reliability.',
            tag: 'Precision'
        },
        {
            href: '/blog/posts/post4', 
            title: 'Live Bidirectional Conversion Mechanics', 
            description: 'The technical side of real-time updates—how typing in one field instantly reflects the precise equivalent in the other.',
            tag: 'Tech'
        },
        {
            href: '/blog/posts/post5', 
            title: 'Automotive and Mechanical Case Studies', 
            description: 'Real-world scenarios where accurate conversion is essential, from engine assembly to torque wrench calibration.',
            tag: 'Practical'
        },
        {
            href: '/blog/posts/post6', 
            title: 'Avoiding Common Conversion Mistakes', 
            description: 'How early rounding or approximate factors lead to failure—and how this tool helps prevent mechanical errors.',
            tag: 'Guide'
        }
    ];
</script>

<svelte:head>
    <title>Insights | AxelBase Torque Blog</title>
    <meta name="description" content="Technical articles and practical guidance on high-accuracy Ft-lb ↔ Nm torque conversion." />
</svelte:head>

<div class="container py-5" in:fly={{ y: 20, duration: 800 }}>
    <header class="text-center mb-5 pb-4 border-bottom">
        <span class="badge rounded-pill px-3 py-2 mb-3 shadow-sm" style="background: var(--brand-chestnut-soft); color: var(--brand-chestnut);">
            Engineering Insights
        </span>
        <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-chestnut)">
            Torque Conversion Blog
        </h1>
        <p class="subtitle mx-auto">
            Deep dives into the science of precision, automotive standards, and the mathematics behind <strong>AxelBase</strong>.
        </p>
    </header>

    <div class="posts-grid">
        {#each posts as post, i}
            <a href="{base}{post.href}" class="card post-card h-100 border-0 shadow-sm" style="transition-delay: {i * 50}ms">
                <div class="card-body p-4 d-flex flex-column">
                    <div class="d-flex justify-content-between align-items-center mb-3">
                        <span class="tag-pill">{post.tag}</span>
                        <small class="text-muted opacity-50">Technical</small>
                    </div>
                    <h2 class="post-title h4 fw-bold">{post.title}</h2>
                    <p class="post-description flex-grow-1">
                        {post.description}
                    </p>
                    <div class="read-more-wrapper">
                        <span class="read-more">Read Full Article</span>
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
                    </div>
                </div>
            </a>
        {/each}
    </div>
</div>

<style>
    .subtitle {
        font-size: 1.15rem;
        color: #6c757d;
        max-width: 650px;
        line-height: 1.6;
    }

    .posts-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
        gap: 2rem;
    }

    .post-card {
        border-radius: 24px !important; /* Bubbly look */
        text-decoration: none !important;
        background: #ffffff;
        transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.3s ease;
    }

    .post-card:hover {
        transform: translateY(-8px);
        box-shadow: 0 15px 35px rgba(99, 58, 52, 0.12) !important;
    }

    .tag-pill {
        background: #f8f9fa;
        color: #6c757d;
        font-size: 0.75rem;
        font-weight: 700;
        text-transform: uppercase;
        padding: 4px 12px;
        border-radius: 10px;
        letter-spacing: 0.5px;
    }

    .post-title {
        color: var(--brand-chestnut);
        line-height: 1.4;
        margin-bottom: 1rem;
    }

    .post-description {
        color: #5a6268;
        font-size: 0.95rem;
        line-height: 1.6;
        margin-bottom: 1.5rem;
    }

    .read-more-wrapper {
        display: flex;
        align-items: center;
        gap: 8px;
        color: var(--brand-chestnut);
        font-weight: 600;
        font-size: 0.9rem;
    }

    .read-more-wrapper svg {
        transition: transform 0.3s ease;
    }

    .post-card:hover .read-more-wrapper svg {
        transform: translateX(5px);
    }

    @media (max-width: 768px) {
        .posts-grid {
            grid-template-columns: 1fr;
        }
        
        .display-4 {
            font-size: 2.2rem;
        }
    }
</style>