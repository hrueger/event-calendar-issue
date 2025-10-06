<script lang="ts">
    import type { PageData } from "./$types";
    import { Calendar, TimeGrid, DayGrid, List, ResourceTimeGrid, ResourceTimeline, Interaction } from "@event-calendar/core";
    import { goto } from "$app/navigation";

    interface Props {
        data: PageData;
    }

    const plugins = [TimeGrid, DayGrid, List, ResourceTimeGrid, ResourceTimeline, Interaction];
    const options: Calendar.Options = {
        locale: "de",
        firstDay: 1,
        view: "dayGridMonth",
        height: "100%",
        headerToolbar: {
            start: "prev,next today",
            center: "title",
            end: "dayGridMonth,timeGridWeek,timeGridDay resourceTimelineMonth,resourceTimelineWeek listYear",
        },
        buttonText: {
            close: "Schließen",
            dayGridMonth: "Monat",
            listDay: "Liste",
            listMonth: "Liste",
            listWeek: "Liste",
            listYear: "Liste",
            timeGridDay: "Tag",
            timeGridWeek: "Woche",
            today: "Heute",
            resourceTimelineMonth: "Veranstalter (Monat)",
            resourceTimelineWeek: "Veranstalter (Woche)",
        },
        resources: [{ id: "f1cda653-d424-43a0-8242-d041ea50a2a7", title: "Tourist Information Immenstadt i. Allgäu" }],
        scrollTime: "09:00:00",
        eventSources: [
            {
                events: async ({ start, end }: Calendar.FetchInfo) => {
                    await new Promise<void>((resolve) => {
                        setTimeout(() => {
                            resolve();
                        }, 200);
                    });
                    return [
                        {
                            id: "69ec99bb-57a7-4b5b-b9ce-6a881b1881a4",
                            start: new Date("2025-09-30T16:30:00.000+02:00"),
                            end: new Date("2025-09-30T18:00:00.000+02:00"),
                            resourceId: "f1cda653-d424-43a0-8242-d041ea50a2a7",
                            title: {
                                html: '<b>Sprichwörterführung "Immer der Nase nach" am 30.09.2025</b> | Sprichwörterführung 2025<br><small>Tourist Information Immenstadt i. Allgäu</small>',
                            },
                            color: "hsl(182, 50%, 50%)",
                            allDay: false,
                            extendedProps: {
                                organizationSlug: "f1cda653-d424-43a0-8242-d041ea50a2a7",
                                seriesSlug: "sprichwoerterfuehrung-2025",
                                eventSlug: "sprichwoerterfuehrung-immer-der-nase-nach-am-30-09-2025",
                            },
                        },
                        {
                            id: "6bd177b6-e469-44b9-b4da-2e048dc19728",
                            start: new Date("2025-10-28T16:30:00.000+01:00"),
                            end: new Date("2025-10-28T18:00:00.000+01:00"),
                            resourceId: "f1cda653-d424-43a0-8242-d041ea50a2a7",
                            title: {
                                html: '<b>Sprichwörterführung "Immer der Nase nach" am 28.10.2025</b> | Sprichwörterführung 2025<br><small>Tourist Information Immenstadt i. Allgäu</small>',
                            },
                            color: "hsl(182, 50%, 50%)",
                            allDay: false,
                            extendedProps: {
                                organizationSlug: "f1cda653-d424-43a0-8242-d041ea50a2a7",
                                seriesSlug: "sprichwoerterfuehrung-2025",
                                eventSlug: "sprichwoerterfuehrung-immer-der-nase-nach-am-28-10-2025",
                            },
                        },
                    ];
                },
            },
        ],
        dayMaxEvents: true,
        nowIndicator: true,
        selectable: false,
        // eventClick: (info) => {
        // 	goto(
        // 		`/organizations/${info.event.extendedProps.organizationSlug}/series/${info.event.extendedProps.seriesSlug}/events/${info.event.extendedProps.eventSlug}`
        // 	);
        // },
    };
</script>

<div class="mt-3 content">
    <Calendar {plugins} {options} />
</div>

<style>
    .content {
        height: calc(100vh - 100px);
    }
    :global(.ec-event-title) {
        font-size: 14px;
    }
</style>
