<script lang="ts">
	import Icon from '$lib/components/Icon.svelte';
	import { t } from '$lib/i18n/i18n';
	import type { Projects as ProjectsData, Project } from '$lib/types/data';
	export let projects: ProjectsData;

	export let isMobileVersion = false;
	export let isDesktopInMobileVersion = false;

	// Card grid everywhere except the phone layout
	$: useGrid = !isMobileVersion || isDesktopInMobileVersion;

	type ProjectCategoryMapped = { key: string; title: string; items: Project[] };

	// Images that look like screenshots fill the card; logos sit on a plate
	let coverImages: Record<string, boolean> = {};

	function isImageUrl(value: string): boolean {
		return value.startsWith('/') || value.startsWith('http');
	}

	function handleImageLoad(event: Event, key: string) {
		const img = event.currentTarget as HTMLImageElement;
		if (!img.naturalWidth || !img.naturalHeight) return;
		const ratio = img.naturalWidth / img.naturalHeight;
		const looksLikeScreenshot = img.naturalWidth >= 480 && ratio >= 1.3 && ratio <= 2.1;
		coverImages = { ...coverImages, [key]: looksLikeScreenshot };
	}

	function getHost(url: string): string {
		try {
			const { hostname, pathname } = new URL(url);
			const host = hostname.replace(/^www\./, '');
			if (host === 'github.com') return 'GitHub';
			if (host.endsWith('.github.io')) return pathname.replace(/\/$/, '').split('/')[1] || host;
			return host;
		} catch {
			return '';
		}
	}

	// Helper to get project categories dynamically
	const getProjectCategories = (proj: ProjectsData): ProjectCategoryMapped[] => {
		return Object.keys(proj).map((key) => ({
			key,
			title: proj[key].title,
			items: proj[key].projects
		}));
	};
</script>

<div class="projects-section" class:mobile={isMobileVersion && !useGrid} class:grid={useGrid}>
	<h2>
		<Icon name="profile_projects" size="22" />
		<span>{$t('profile.projects')}</span>
	</h2>

	{#if useGrid}
		{#each getProjectCategories(projects) as category, i (i)}
			{#if category.items && category.items.length > 0}
				<section class="category">
					<h3 class="category-title">
						{category.title}
						<span class="category-count">{category.items.length}</span>
					</h3>
					<div class="cards">
						{#each category.items as project, j (j)}
							{@const key = `${category.key}-${j}`}
							<a href={project.url} target="_blank" rel="noopener noreferrer" class="card">
								<div class="card-media" class:cover={coverImages[key]}>
									{#if project.image && isImageUrl(project.image)}
										<img
											src={project.image}
											alt={project.name}
											loading="lazy"
											on:load={(e) => handleImageLoad(e, key)}
										/>
									{:else if project.image}
										<span class="card-emoji">{project.image}</span>
									{/if}
								</div>
								<div class="card-body">
									<h4>{project.name}</h4>
									<p title={project.description}>{project.description}</p>
									{#if getHost(project.url)}
										<span class="card-host">
											{getHost(project.url)}
											<span class="card-arrow" aria-hidden="true">↗</span>
										</span>
									{/if}
								</div>
							</a>
						{/each}
					</div>
				</section>
			{/if}
		{/each}
	{:else}
		<div class="projects-container mobile">
			{#each getProjectCategories(projects) as category, i (i)}
				{#if category.items && category.items.length > 0}
					<h2 class="project-category-title mobile">
						{category.title}
					</h2>
					<div class="projects-list mobile">
						{#each category.items as project, j (j)}
							<a
								href={project.url}
								target="_blank"
								rel="noopener noreferrer"
								class="project-card-link mobile"
							>
								<div class="project-card mobile">
									<div class="project-image mobile">
										{#if project.image && isImageUrl(project.image)}
											<img src={project.image} alt={project.name} class="mobile" />
										{:else if project.image}
											<span class="project-emoji">{project.image}</span>
										{/if}
									</div>
									<div class="project-details mobile">
										<h3 class="mobile">{project.name}</h3>
										<p class="mobile">{project.description}</p>
									</div>
								</div>
							</a>
						{/each}
					</div>
				{/if}
			{/each}
		</div>
	{/if}
</div>

<style>
	.projects-section {
		display: flex;
		flex-direction: column;
		gap: 25px;
	}

	.projects-section > h2 {
		color: var(--win-accent);
		margin: 0;
		font-size: 22px;
		display: flex;
		align-items: center;
		gap: 8px;
	}

	/* Card grid (Windows and basic version on desktop) */
	.projects-section.grid {
		gap: 40px;
		padding-bottom: 40px;
	}

	.category {
		display: flex;
		flex-direction: column;
		gap: 18px;
	}

	/* Same section heading as Certifications */
	.category-title {
		display: flex;
		align-items: center;
		gap: 10px;
		margin: 0;
		padding-bottom: 8px;
		border-bottom: 1px solid var(--taskbar-active);
		font-size: 18px;
		font-weight: 600;
		color: var(--win-accent);
	}

	.category-count {
		font-size: 0.75rem;
		font-weight: 600;
		color: var(--text-secondary);
		background-color: var(--window-header);
		border-radius: 999px;
		padding: 2px 8px;
	}

	.cards {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
		gap: 16px;
	}

	.card {
		display: flex;
		flex-direction: column;
		background-color: var(--window-header);
		border: 1px solid var(--border-light);
		border-radius: 10px;
		overflow: hidden;
		color: inherit;
		text-decoration: none;
		transition:
			transform 0.2s ease,
			border-color 0.2s ease,
			box-shadow 0.2s ease;
	}

	.card:hover,
	.card:focus-visible {
		transform: translateY(-3px);
		border-color: var(--win-accent);
		box-shadow: var(--shadow-medium);
		outline: none;
	}

	.card-media {
		aspect-ratio: 16 / 10;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 22px;
		background-color: #f2f2f2;
		overflow: hidden;
	}

	.card-media img {
		max-width: 100%;
		max-height: 100%;
		object-fit: contain;
		transition: transform 0.3s ease;
	}

	.card-media.cover {
		padding: 0;
		background-color: var(--window-bg);
	}

	.card-media.cover img {
		width: 100%;
		height: 100%;
		max-width: none;
		max-height: none;
		object-fit: cover;
		object-position: top center;
	}

	.card:hover .card-media img {
		transform: scale(1.04);
	}

	.card-emoji {
		font-size: 56px;
		line-height: 1;
	}

	.card-body {
		flex: 1;
		display: flex;
		flex-direction: column;
		gap: 6px;
		padding: 14px 16px 16px;
		border-top: 1px solid var(--border-light);
	}

	.card-body h4 {
		margin: 0;
		font-size: 1rem;
		font-weight: 600;
		color: var(--text-primary);
	}

	.card:hover .card-body h4 {
		color: var(--win-accent);
	}

	.card-body p {
		margin: 0;
		font-size: 0.85rem;
		line-height: 1.5;
		color: var(--text-secondary);
		display: -webkit-box;
		-webkit-line-clamp: 3;
		line-clamp: 3;
		-webkit-box-orient: vertical;
		overflow: hidden;
	}

	.card-host {
		margin-top: auto;
		padding-top: 8px;
		font-size: 0.75rem;
		color: var(--text-secondary);
		display: flex;
		align-items: center;
		gap: 4px;
	}

	.card:hover .card-arrow {
		color: var(--win-accent);
	}

	.project-emoji {
		font-size: 72px;
		line-height: 1;
	}

	/* Phone version styles */
	.projects-section.mobile {
		padding: 0 10px;
	}

	.projects-container.mobile {
		display: flex;
		flex-direction: column;
		gap: 15px;
		margin-bottom: 60px;
	}

	.projects-list.mobile {
		display: flex;
		flex-direction: column;
		gap: 15px;
		margin-bottom: 30px;
	}

	.project-card-link.mobile {
		text-decoration: none;
		color: inherit;
		cursor: pointer;
		display: block;
	}

	.project-card.mobile {
		background-color: var(--window-header);
		border-radius: 8px;
		overflow: hidden;
		box-shadow: var(--shadow-light);
		transition:
			transform 0.2s,
			box-shadow 0.2s;
		display: flex;
		flex-direction: column;
		border-left: 4px solid transparent;
	}

	.project-card.mobile:hover {
		transform: translateX(5px);
		box-shadow: var(--shadow-medium);
		border-left: 4px solid var(--win-accent);
	}

	.project-image.mobile {
		width: 100%;
		height: 160px;
		overflow: hidden;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.project-image.mobile img {
		width: auto;
		height: auto;
		max-width: 90%;
		max-height: 90%;
		object-fit: contain;
		transition: transform 0.3s ease;
	}

	.project-card.mobile:hover .project-image.mobile img {
		transform: scale(1.05);
	}

	.project-details.mobile {
		padding: 15px;
		flex: 1;
		display: flex;
		flex-direction: column;
	}

	.project-details.mobile h3 {
		margin: 0 0 10px 0;
		font-size: 1.1rem;
		color: var(--win-accent);
	}

	.project-details.mobile p {
		margin: 0;
		font-size: 0.9rem;
		line-height: 1.5;
		color: var(--text-primary);
	}

	.project-category-title.mobile {
		color: var(--win-accent);
		font-size: 1.1rem;
		margin: 20px 0 15px 0;
		padding-bottom: 8px;
		border-bottom: 1px solid var(--taskbar-active);
	}

	@media (min-width: 600px) {
		.project-card.mobile {
			flex-direction: row;
		}

		.project-image.mobile {
			width: 200px;
			min-width: 200px;
			height: 140px;
			display: flex;
			align-items: center;
			justify-content: center;
		}
	}
</style>
