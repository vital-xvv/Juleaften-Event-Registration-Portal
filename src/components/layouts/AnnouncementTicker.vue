<script setup>
    defineProps({
        message: {
            type: String,
            required: true,
        },
    })
</script>

<template>
    <div class="registration-announcement" role="note">
        <div class="announcement-track">
            <span
                v-for="copy in 12"
                :key="copy"
                :aria-hidden="copy > 1 ? 'true' : null"
            >
                {{ message }}
            </span>
        </div>
    </div>
</template>

<style scoped>
.registration-announcement {
    position: relative;
    display: flex;
    height: 2.1rem;
    align-items: center;
    overflow: hidden;
    box-sizing: border-box;
    background: #090909;
    color: #ffd166;
    border-bottom: 1px solid rgba(255, 209, 102, 0.5);
    box-shadow: inset 0 0 18px rgba(184, 21, 21, 0.24), 0 2px 10px rgba(0, 0, 0, 0.3);
    text-align: center;
    font-size: 0.9rem;
    font-weight: 750;
    letter-spacing: 0.04em;
    text-shadow: 0 0 12px rgba(255, 190, 75, 0.55);
}

.announcement-track {
    display: flex;
    width: max-content;
    animation: announcement-scroll 40s linear infinite reverse;
}

.announcement-track span {
    padding: 0.55rem 2rem;
    white-space: nowrap;
}

.registration-announcement::before {
    position: absolute;
    top: 0;
    right: 0;
    left: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, #b81515, #ffd166, #b81515, transparent);
    content: "";
}

@keyframes announcement-scroll {
    to {
        transform: translateX(-50%);
    }
}

@media (prefers-reduced-motion: reduce) {
    .announcement-track {
        width: 100%;
        justify-content: center;
        animation: none;
    }

    .announcement-track span {
        padding: 0.55rem 1rem;
    }
}

@media screen and (max-width: 450px) {
    .registration-announcement {
        font-size: 0.78rem;
    }

    .announcement-track span {
        padding: 0.45rem 1.5rem;
    }
}
</style>
